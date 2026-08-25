# 卫星可视化功能·源码与 Cesium API 统计（原生 Cesium 迁移用）

> 适用仓库：`grafana-plugins/3d-orbit-attitude-plugin`（Grafana 插件，渲染层为 **Resium = React 版 Cesium**）。
> 你的目标项目使用**原生 Cesium**，因此本文按「功能名称 / 所属源码文件 / 关键函数 / 信息输入来源 / 绘制方法 / 对应 Cesium API」统计，
> 底层 API 与算法可直接平移，仅需把 Resium 组件换成原生 `viewer.entities.add(...)`。

---

## （1）卫星三维模型加载

**是否包含静态模型：是 ✅**
- 静态模型文件：[`src/static/models/ACRIMSAT-A.glb`](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/static/models/ACRIMSAT-A.glb)
- 对外访问路径：`public/plugins/lucasbremond-satellitevisualizer-panel/static/models/ACRIMSAT-A.glb`
- 默认取该本地 glb，但也可切换为 Cesium Ion 资产 ID。

| 项 | 内容 |
|---|---|
| **功能名称** | 卫星三维模型加载（AssetMode.Model） |
| **所属源码文件** | `src/components/SatelliteVisualizer.tsx`（资源加载）、`src/components/entities/CesiumEntityRenderers.tsx`（渲染） |
| **关键函数** | ① 资源加载 `useEffect`（[SatelliteVisualizer.tsx L1333-1347](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/components/SatelliteVisualizer.tsx#L1333-L1347)）：`IonResource.fromAssetId(...)` / `setSatelliteResource(options.modelAssetUri)`；<br>② 渲染 `SatelliteEntityRenderer`（[CesiumEntityRenderers.tsx L80](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/components/entities/CesiumEntityRenderers.tsx#L80)）内 `<ModelGraphics uri scale minimumPixelSize maximumScale>` |
| **信息输入来源** | 面板设置 `options.modelAssetId`（Cesium Ion 资产）或 `options.modelAssetUri`（本地 glb 路径 / 任意 URL 字符串） |
| **绘制方法** | 构造资源 → 塞进实体 `.model`；模型仅在 `position` + `orientation`（该实体）生效，随姿态旋转 |
| **对应 Cesium API** | `IonResource.fromAssetId(id, {accessToken})`、实体 `.model = { uri, scale, minimumPixelSize, maximumScale }`（原生：`viewer.entities.add({ model:{...} })`） |

> 另有点模式 `AssetMode.Point`：用 `<PointGraphics pixelSize color>` → 实体 `.point`。非模型，但同处实体渲染。

---

## （2）卫星轨迹线绘制

| 项 | 内容 |
|---|---|
| **功能名称** | 卫星轨道轨迹线绘制（含已观测/预测分段） |
| **所属源码文件** | `src/parsers/satelliteParser.ts`（数据→位置属性）、`src/components/entities/CesiumEntityRenderers.tsx`（渲染） |
| **关键函数** | ① `parseSatellites`（[satelliteParser.ts L33](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/parsers/satelliteParser.ts#L33)）→ 建 `SampledPositionProperty` + `setInterpolationOptions` + 逐点 `addSample`；<br>② `SatelliteEntityRenderer`（[CesiumEntityRenderers.tsx L172-180](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/components/entities/CesiumEntityRenderers.tsx#L172-L180)）→ `<PathGraphics width material leadTime trailTime>`；<br>③ 预测段用 `SampledPositionProperty` 子集 + 拆分 `TimeInterval`（[L110-141](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/components/entities/CesiumEntityRenderers.tsx#L110-L141)） |
| **信息输入来源** | DataFrame 的 `Time / Longitude / Latitude / Altitude` 字段；随 `options.coordinatesType` 走三种坐标分支：`Geodetic`（`Cartesian3.fromDegrees`）、`CartesianFixed`（直接当 ECEF）、`CartesianInertial`（用 `Transforms.computeIcrfToFixedMatrix` 转 ECEF） |
| **绘制方法** | 位置属性挂实体 `.position`；`.path` 轨迹线用 `leadTime/trailTime`（相对时钟时间前/后延伸），随时间播自动伸缩 |
| **对应 Cesium API** | `SampledPositionProperty(ReferenceFrame.FIXED)`、`.setInterpolationOptions({interpolationDegree:5, interpolationAlgorithm:LagrangePolynomialApproximation})`、`.addSample(t, Cartesian3.fromDegrees(...))`、实体 `.path`、`TimeIntervalCollection/TimeInterval`（availability）、`JulianDate.fromDate` |

---

## （3）卫星姿态变化

| 项 | 内容 |
|---|---|
| **功能名称** | 卫星姿态（时间变化） |
| **所属源码文件** | `src/parsers/satelliteParser.ts`（默认姿态）、`src/components/SatelliteVisualizer.tsx`（场景3实时姿态覆盖）、`src/components/entities/CesiumEntityRenderers.tsx`（姿态使用） |
| **关键函数** | ① `parseSatellites` → `new SampledProperty(Quaternion)` + 逐点 `orientation.addSample(time, new Quaternion(qx,qy,qz,qs))`（无四元数则给单位四元数）；<br>② 挂实体：`<Entity orientation={satellite.orientation}>`；<br>③ 场景3覆盖：`(sat as any).orientation = new CallbackProperty((time)=>{...}, false)`（[SatelliteVisualizer.tsx L1062-1228](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/components/SatelliteVisualizer.tsx#L1062-L1228)），内含单位四元数→GS指向地面站 + 姿态异常注入（`Quaternion.fromAxisAngle` / `Quaternion.slerp`） |
| **信息输入来源** | 数据字段 `qx / qy / qz / qs`（四元数）；缺省填单位四元数；场景3则无外部四元数，由 `CallbackProperty` 每帧实时计算（对地心/太阳/地面站指向 + 异常窗口 slerp） |
| **绘制方法** | 实体 `.orientation` 绑定姿态属性 → Cesium 驱动模型/箭头随姿态旋转；配合 `Matrix3.fromQuaternion + Quaternion.multiply` 在渲染回调里把局部轴转到世界系 |
| **对应 Cesium API** | `SampledProperty(Quaternion)`、`.addSample(t, new Quaternion(...))`、实体 `.orientation`、`CallbackProperty(fn,false)`、`Quaternion.multiply / fromRotationMatrix / fromAxisAngle / slerp`、`Matrix3.fromQuaternion` |

---

## （4）卫星姿态辅助坐标系绘制

提供 **4 种**坐标轴系：Body 本体系 / LVLH 轨道系 / ITRF 地固系 / ICRF 惯性系。方向差异完全由各自的 `orientation` 决定；绘制共用同一渲染器。

| 项 | 内容 |
|---|---|
| **功能名称** | 姿态辅助坐标系（Body / LVLH / ITRF / ICRF 轴向） |
| **所属源码文件** | `src/components/SatelliteVisualizer.tsx`（四种 orientation 属性计算 + 轴向量定义）、`src/components/entities/CesiumEntityRenderers.tsx`（`BodyAxesRenderer` 绘制） |
| **关键函数** | 方向计算（[SatelliteVisualizer.tsx](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/components/SatelliteVisualizer.tsx)）：<br>· `computeLVLHOrientation`（[L358](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/components/SatelliteVisualizer.tsx#L358)）<br>· `computeITRFOrientation`（[L436](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/components/SatelliteVisualizer.tsx#L436)）<br>· `computeICRFOrientation`（[L461](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/components/SatelliteVisualizer.tsx#L461)）<br>· 轴向量定义 `attitudeVectors / lvlhVectors / itrfVectors / icrfVectors`（[L318-355](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/components/SatelliteVisualizer.tsx#L318-L355)）<br>绘制：`BodyAxesRenderer`（[CesiumEntityRenderers.tsx L613](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/components/entities/CesiumEntityRenderers.tsx#L613)） |
| **信息输入来源** | 卫星 `.position`（LVLH 需按速度算，速度由相邻采样点差分）；卫星 `.orientation`；ICRF 额外用当前时间 `Transforms.computeIcrfToFixedMatrix`；ITRF 用固有 ECEF（单位四元数） |
| **绘制方法** | `BodyAxesRenderer`：对每个轴向量 `(1,0,0)(0,1,0)(0,0,1)`，`CallbackProperty` 每帧取 `orient=orientation.getValue(t)`，`Matrix3.multiplyByVector(Matrix3.fromQuaternion(orient), axis)` 转到 ECEF，得 `[起点pos, 终点pos]` → 实体 `.polyline`（`PolylineArrowMaterialProperty`）+ 轴尖 `.label`；轴长在 `scene.postRender` 用 `getScaledLength()` 随相机距离更新（缓存 ref 防抖动） |
| **对应 Cesium API** | 实体 `.orientation` + `.polyline.positions = CallbackProperty`、`PolylineArrowMaterialProperty`、`ArcType.NONE`、`Matrix3.fromQuaternion / multiplyByVector / getColumn`、`Cartesian3.add / multiplyByScalar / normalize / negate / cross / subtract`、`Quaternion.fromRotationMatrix`、`Transforms.computeIcrfToFixedMatrix`、`SampledProperty(Quaternion)`、`viewer.scene.postRender` |

### 四轴系方向差异速查

| 坐标系 | 局部轴含义 | orientation 随时间如何变化 | 关键 Cesium API |
|---|---|---|---|
| **Body 本体系** | X/Y/Z 卫星本体 | 直接用 parser 原始四元数 | `SampledProperty(Quaternion)` |
| **LVLH 轨道系** | R 径向 / A 沿迹 / C 法向 | 由位置+速度实时算：Z=−r(地心)，Y=速度，X=Y×Z，正交化 → `Quaternion.fromRotationMatrix`；再采样成属性 | `Cartesian3.normalize/negate/cross`、`Matrix3`、`Quaternion.fromRotationMatrix` |
| **ITRF 地固系** | X→本初子午线，Y→东经90°，Z→北极 | 与 ECEF 一致 → 每样本恒单位四元数（注意逐样本 `new Quaternion`，不能用被 freeze 的 `Quaternion.IDENTITY`） | `SampledProperty(Quaternion)` |
| **ICRF 惯性系** | X→春分点，Y→，Z→北天极 | 每时刻 `Transforms.computeIcrfToFixedMatrix(t)` → 转四元数采样（判空跳过） | `Transforms.computeIcrfToFixedMatrix`、`Quaternion.fromRotationMatrix` |

---

## 原生 Cesium 迁移对照小结

| 功能 | Resium 组件 → 原生 Cesium |
|---|---|
| 模型 | `<ModelGraphics>` → `entity.model` |
| 轨迹 | `<PathGraphics>` → `entity.path` |
| 姿态 | `Entity orientation` → `entity.orientation` |
| 坐标轴/锥/动态线 | `<PolylineGraphics positions={CallbackProperty}>` → `entity.polyline.positions = new Cesium.CallbackProperty(fn, false)` |
| 时间播放 | Clock → `viewer.clock.currentTime / shouldAnimate / multiplier` |

> 迁移注意点沿用前文结论：采样对象勿用被 freeze 的常量（逐样本 `new`）、实体 position 不能用 `Cartesian3.ZERO`、不在 `CallbackProperty` 内读相机（用 `postRender` 缓存）、`computeIcrfToFixedMatrix` 需判空、建议显式设 `clock.startTime/stopTime/currentTime` 为数据时间范围。