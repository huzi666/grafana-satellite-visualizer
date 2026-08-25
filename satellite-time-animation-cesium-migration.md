# 卫星轨道 / 姿态 / 坐标轴动态动画 — Cesium API 解析与 Vue+Cesium 迁移评估

> 针对仓库 `grafana-plugins/3d-orbit-attitude-plugin`（Grafana 插件，基于 **Resium** = React 版 Cesium）。
> 目标：搞清楚「轨道、姿态、可显示的几类坐标轴」在时间变化时是如何动态变化的、各使用了哪些 Cesium API，
> 并评估迁移到 **Vue + Cesium（vue-cesium 或原生 cesium）** 项目是否可行。

---

## 1. 一句话结论

**高度可行。** 这个插件的「动态」本质上全部是 Cesium 提供的**属性系统（Property system）+ 时钟（Clock）+ 插值（Interpolation）**驱动的，
Resium 只是把这些 Cesium 原生 API 用 React 声明式地包了一层。底层没有任何私有逻辑被锁定在 React 里，
**所有核心算法都是纯 Cesium JS API**，完全可以平移到 Vue 中用 `viewer.entities.add(...)` 命令式调用复刻。

| | 原项目（Grafana 插件） | 你的目标项目 | 说明 |
|---|---|---|---|
| 渲染层 | Resium (`<Viewer>`/`<Entity>`/`<PathGraphics>`…) | vue-cesium (`<vc-viewer>`/`<vc-entity>`…) 或原生 `viewer.entities.add()` | 都是对同一个 Cesium 的封装，映射简单 |
| 动态数据 | Cesium `SampledPositionProperty` / `SampledProperty` / `CallbackProperty` | 同左 | **同一套 API，直接照搬** |
| 时间驱动 | Cesium `Clock`（`currentTime` / `shouldAnimate` 控制播放） | 同左 | **同一套 API** |
| 数据来源 | Grafana DataFrame + 后端服务器 | 你自己的 JSON / API | 只需按字段喂给上面的 Property |

---

## 2. 相关源码位置速查

| 职责 | 文件 |
|---|---|
| 卫星轨道/姿态/可用区间解析（把数据灌进 Cesium Property） | [`src/parsers/satelliteParser.ts`](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/parsers/satelliteParser.ts) |
| 四种姿态坐标系（Body/LVLH/ITRF/ICRF）的 orientation 计算 | [`src/components/SatelliteVisualizer.tsx`](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/components/SatelliteVisualizer.tsx) |
| 实体渲染（卫星模型/轨迹/坐标轴/传感器/椭圆体/太阳） | [`src/components/entities/CesiumEntityRenderers.tsx`](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/components/entities/CesiumEntityRenderers.tsx) |
| Viewer/Clock 配置 | [`src/components/SatelliteVisualizer.tsx`](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/components/SatelliteVisualizer.tsx) |

---

## 3. 卫星轨道（Orbit）

### 3.1 位置采样 — `SampledPositionProperty`
在 `satelliteParser.ts` 中把每一行数据（时间 + 经纬高）插值为一条随时间变化的连续位置曲线：

```ts
const position = new SampledPositionProperty(ReferenceFrame.FIXED);   // ECEF 地固系
position.setInterpolationOptions({
  interpolationDegree: 5,                                        // 5 阶 → 更平滑的轨道近似
  interpolationAlgorithm: LagrangePolynomialApproximation,       // 拉格朗日插值
});
for (let i = 0; i < numPoints; i++) {
  const time = JulianDate.fromDate(new Date(timeData[i]));
  const pos = Cartesian3.fromDegrees(lon, lat, alt);             // 地理系 → ECEF
  position.addSample(time, pos);                                 // 逐点采样
}
```

**关键 API：**
- `SampledPositionProperty(ReferenceFrame.FIXED)` — 位置属性的基类
- `.setInterpolationOptions({ interpolationDegree, interpolationAlgorithm: LagrangePolynomialApproximation })` — 插值平滑
- `.addSample(time, position)` — 按时间点打样本
- `Cartesian3.fromDegrees(lon, lat, alt)` — 地理坐标转 ECEF 笛卡尔坐标
- `JulianDate.fromDate(...)` — JS 时间转 Cesium 儒略日

### 3.2 轨迹线 — `PathGraphics`
把位置属性挂到实体的 `position` + `path` 上，轨迹随时钟自动延长/缩短：

```tsx
<Entity position={satellite.position} availability={satellite.availability}>
  <PathGraphics
    width={options.trajectoryWidth}
    material={trajectoryColor}
    leadTime={options.trajectoryLeadTime}   // 时钟前方画多长
    trailTime={options.trajectoryTrailTime} // 时钟后方画多长
  />
</Entity>
```

**关键 API：**
- 实体 `.position` ← 位置属性
- `entity.path`（`PathGraphics`）— 轨迹线；`leadTime/trailTime` 让画线跟随时钟，实现“绕着钟走”的动态效果
- 实体 `availability` = `TimeIntervalCollection`，控制实体只在数据时间范围内显示

> 该插件还把轨迹分成“已观测/预测”两段（`SampledPositionProperty` 子集 + 不同的 `TimeInterval`），
> 用虚线叠加实线表示预测段。这是扩展细节，迁移时可选。

---

## 4. 卫星姿态（Attitude / Orientation）

### 4.1 姿态采样 — `SampledProperty(Quaternion)`
姿态由每一时刻的四元数 `(qx,qy,qz,qs)` 采样而来，同样是时间插值：

```ts
const orientation = new SampledProperty(Quaternion);
...
orientation.addSample(time, new Quaternion(qx, qy, qz, qs));  // 每个时间点一个四元数
// 若无四元数数据，则给单位四元数
```

然后挂到实体上：`<Entity orientation={satellite.orientation}>`，实体（尤其是 3D 模型的朝向）就会随姿态旋转。

**关键 API：**
- `SampledProperty(Quaternion)` — 任意类型的采样属性（这里存四元数）
- `Quaternion(qx,qy,qz,qs)` — 四元数
- 实体 `.orientation` ← 姿态属性；配合 `ModelGraphics` 让卫星模型跟着姿态转

### 4.2 姿态的动态运算中用到的数学 API（都在渲染回调里用）
- `Quaternion.multiply(q1, q2, out)` — 四元数相乘（如 卫星姿态 × 传感器体轴四元数 → 传感器世界姿态）
- `Quaternion.fromRotationMatrix(matrix)` — 旋转矩阵 → 四元数
- `Quaternion.fromAxisAngle(axis, angle, out)` — 绕轴旋转（用于姿态异常注入时的倾斜）
- `Quaternion.slerp(q1, q2, t, out)` — 四元数球面线性插值（用于场景 3 姿态异常随时间过渡）
- `Matrix3.fromQuaternion(q)` — 四元数 → 旋转矩阵
- `Matrix3.multiplyByVector(M, v, out)` — 旋转一个向量（把局部坐标轴转到世界系）
- `Matrix3.getColumn(M, col, out)` / `Matrix3.multiplyByVector` — 取方向向量

---

## 5. 可显示的几类坐标轴（动态方向）

这是你最关心的部分。插件提供了 **4 种**可切换的坐标轴系，每一种都通过“**给实体一个随时间变化的 orientation，再用 `CallbackProperty` 把局部轴向量旋转到世界系画线**”来实现动态方向。

统一渲染组件是 `BodyAxesRenderer`（[CesiumEntityRenderers.tsx](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/components/entities/CesiumEntityRenderers.tsx#L613-L743)）：对每个轴 `(1,0,0)/(0,1,0)/(0,0,1)`，用卫星的 `orientation` 在每一帧把它们旋转到 ECEF，得到线的终点。

```tsx
<Entity availability={satellite.availability}>
  <PolylineGraphics positions={new CallbackProperty((time) => {
    return getAxisSegment(satellite.position.getValue(time),
                          satellite.orientation.getValue(time),
                          vector.axis, vectorLength);  // [起点, 终点]
  }, false)} material={new PolylineArrowMaterialProperty(color)} />
</Entity>
```

坐标轴长度不是常数，会随相机距离在 `scene.postRender` 里用 `getScaledLength()` 更新（存在 ref 里，避免每帧抖动）。

### 5.1 四种轴向如何得到各自的方向（核心差异只在 orientation）

| 坐标系 | 显示内容 | orientation 如何随时间变化 | 关键 Cesium API |
|---|---|---|---|
| **Body 本体系** | X/Y/Z（卫星本体系） | 直接用 parser 里的原始四元数 `satellite.orientation` | `SampledProperty(Quaternion)` |
| **LVLH 轨道系** | R 径向 / A 沿迹 / T 法向（Cross-track） | 由位置+速度**实时算**：Z=朝地心（−r），Y=沿速度方向，X=Y×Z，正交化后 `Quaternion.fromRotationMatrix`，再采样成 `SampledProperty(Quaternion)` | `Cartesian3.cross / submormalize / negate`，`Matrix3`，`Quaternion.fromRotationMatrix`，`SampledProperty(Quaternion)` |
| **ITRF 地固系** | X→本初子午线，Y→东经90°，Z→北极 | 与 ECEF 完全一致 → 恒为单位四元数（identity），轴向量直接画在 ECEF 里 | `SampledProperty(Quaternion)`（每样本 new 单位四元数，注意不能用 `Quaternion.IDENTITY`，它被 freeze 了） |
| **ICRF 惯性系** | X→春分点，Z→北天极 | 每时刻用 `Transforms.computeIcrfToFixedMatrix(time)` 得到 ICRF→ECEF 旋转矩阵，转四元数采样 | `Transforms.computeIcrfToFixedMatrix(time)`，`Quaternion.fromRotationMatrix(matrix)`，`SampledProperty(Quaternion)` |

其中 LVLH 的实时计算（`computeLVLHOrientation`）关键片段：

```ts
const zAxis = normalize(negate(position));              // 指向地心 = nadir
const yAxis = normalize(velocity);                      // 沿迹
const xAxis = normalize(cross(yAxis, zAxis));           // 法向 crosstrack
const yAxisOrtho = cross(zAxis, xAxis);                 // 重新正交
const rotationMatrix = new Matrix3(
  xAxis.x, yAxisOrtho.x, zAxis.x,
  xAxis.y, yAxisOrtho.y, zAxis.y,
  xAxis.z, yAxisOrtho.z, zAxis.z
);
const quaternion = Quaternion.fromRotationMatrix(rotationMatrix);
```

> 速度通过相邻采样点的位置差分求得。

---

## 6. 时间驱动机制（一切“动态”的源头）

所有动态都源于 Cesium `Clock`：

- `viewer.clock.currentTime` — 当前时间，播放时持续前移
- `viewer.clock.shouldAnimate` — true 则播放（1x/2x/反向等由 `multiplier` 控制）
- `.position.getValue(time)` / `.orientation.getValue(time)` — 每个渲染帧用当前时钟时间对 Property 求值，插值出位置/姿态

轨迹的 `leadTime/trailTime`、实体 `availability` 都相对于该时钟时间计算，
于是“时钟走 → 位置插值 → 姿态插值 → 轴向量旋转 → 轨迹伸缩”整条链条自动更新。

---

## 7. 附带组件用到的 API（迁移会用到的话）

| 功能 | API |
|---|---|
| 传感器视锥 | `PolylineGraphics` + `CallbackProperty`（每帧生成锥网格）；`Quaternion.multiply`（传感器姿态=卫星×传感器体轴）；`ArcType.NONE` |
| 视锥地面足迹 / 天球投影 | `PolygonGraphics.hierarchy = CallbackProperty` → `PolygonHierarchy`；`Ellipsoid.WGS84.maximumRadius*100` 作天球半径 |
| 不确定度椭圆体 | 实体 `position` + 实体 `orientation=CallbackProperty` + `EllipsoidGraphics.radii=CallbackProperty`；姿态由 LVLH 实时算 |
| 太阳位置 | `Simon1994PlanetaryPositions.computeSunPositionInEarthInertialFrame(time)` 得到 ECI 位置，再用 `Transforms.computeIcrfToFixedMatrix(time)` 转 ECEF |
| 天赤道/赤经赤纬网格 | 预算好一系列 `Cartesian3` 折线 → `PolylineGraphics`；标签 → `LabelGraphics` |

`SatelliteVisualizer.tsx` 里也有 `Transforms.preloadIcrfFixed(timeInterval)`（ICRF 定位用）和一个 `Transforms.preloadIcrfFixed`。

---

## 8. 迁移到 Vue + Cesium 的代码映射示例

Resium 组件 → vue-cesium / 原生 cesium 的对应关系：

| Resium | vue-cesium | 原生 Cesium |
|---|---|---|
| `<Viewer animation={..} timeline={..}>` | `<vc-viewer>` | `new Cesium.Viewer(...)` |
| `<Entity position orientation availability>` | `<vc-entity :position :orientation :availability>`（或 `viewer.entities.add({...})`） | `viewer.entities.add({position, orientation, availability})` |
| `<PathGraphics>` / `<PolylineGraphics>` / `<ModelGraphics>` / `<EllipsoidGraphics>` / `<PolygonGraphics>` / `<LabelGraphics>` / `<PointGraphics>` | 对应 `<vc-...>` 组件或 `entity.path/polyline/model/...` | entity 的 `path/polyline/model/ellipsoid/polygon/label/point` 属性 |

**原生 Cesium 命令式写法（可直接用在 Vue 里，最省事）：**

```js
// 1. 轨道
const position = new Cesium.SampledPositionProperty(Cesium.ReferenceFrame.FIXED);
position.setInterpolationOptions({ interpolationDegree: 5, interpolationAlgorithm: Cesium.LagrangePolynomialApproximation });
rows.forEach(r => position.addSample(Cesium.JulianDate.fromDate(new Date(r.t)), Cesium.Cartesian3.fromDegrees(r.lon, r.lat, r.alt)));

// 2. 姿态
const orientation = new Cesium.SampledProperty(Cesium.Quaternion);
rows.forEach(r => orientation.addSample(..., new Cesium.Quaternion(r.qx, r.qy, r.qz, r.qs)));

// 3. 实体
const ent = viewer.entities.add({
  position, orientation,
  availability: new Cesium.TimeIntervalCollection([
    new Cesium.TimeInterval({ start, stop }),
  ]),
  path: { width: 3, material: Cesium.Color.fromCssColorString('#ff0'),
          leadTime, trailTime },
  model: { uri: '/model.glb', scale, minimumPixelSize },
});

// 4. 坐标轴（Body）：每帧把局部轴转世界
ent.addProperty... // 或用单独 entity
viewer.entities.add({
  availability: ent.availability,
  polyline: {
    positions: new Cesium.CallbackProperty((t) => {
      const pos = position.getValue(t), q = orientation.getValue(t);
      const axis = Cesium.Matrix3.multiplyByVector(Cesium.Matrix3.fromQuaternion(q),
                             new Cesium.Cartesian3(1,0,0), new Cesium.Cartesian3());
      const end = Cesium.Cartesian3.add(pos, Cesium.Cartesian3.multiplyByScalar(axis, L, new Cesium.Cartesian3()), new Cesium.Cartesian3());
      return [pos, end];
    }, false),
    arcType: Cesium.ArcType.NONE,
  },
});

// LVLH / ITRF / ICRF：只需替换 orientation（见第 5 节算法），渲染代码相同

// 5. 播放控制
viewer.clock.shouldAnimate = true;
viewer.clock.multiplier = 1;
// clock 的时间范围最好设成数据区间：
viewer.clock.startTime = start; viewer.clock.stopTime = stop; viewer.clock.currentTime = start;
```

---

## 9. 迁移可行性评估 & 注意事项

### 可行性
- **核心逻辑 100% 可复用**：轨道采样、姿态采样、LVLH/ITRF/ICRF 姿态计算、坐标轴渲染、Clock 播放，
  全是 Cesium 原生 API + 少量纯数学（四元数/向量/矩阵），没有 React 依赖，可直接抄进 Vue。
- **只用替换 UI 层**：把 Resium 的声明式 `<Entity>` 换成 vue-cesium 组件或 `viewer.entities.add()` 即可。

### 注意点（原项目踩过的坑，迁移时避开）
1. **`SampledProperty(Quaternion)` 的样本对象不能被 `Object.freeze`**。
   用 `Quaternion.IDENTITY`（被 freeze）做每个采样对象会在插值写入时静默失败 —— 务必每个样本 `new Quaternion(...)`。
2. **`Cartesian3.ZERO` 不能作为实体 position**：Cesium 对零向量归一化会得 NaN 崩溃。原项目用 `(0,0,1)` 1 米偏移代替。
3. **不要在 `CallbackProperty` 里读相机位置**做轴/锥长度：每帧切换会导致抖动/突变。
   原项目在 `scene.postRender` 里更新长度并缓存到 ref，回调只读缓存。
4. **`CallbackProperty` 的 `isConstant` 参数**：动态数据用 `false`（如轴线段、锥、椭圆体半径/朝向）；纯静态用 `true` 以省性能。
5. **`Transforms.computeIcrfToFixedMatrix(time)`** 在特定时间可能返回 `undefined`（超出 EOP 数据范围），要判空跳过，否则该帧会崩。
6. **Clock 范围**：建议把 `clock.startTime/stopTime/currentTime` 显式设为数据时间范围，否则播放边界与 `availability`/`leadTime` 不一致。
7. **依赖打包**：Cesium 体积大，Vue 项目配置好 source 映射与 tree-shaking；vue-cesium 已内置按需注册。
8. **坐标系选项**：parser 支持 `Geodetic / CartesianFixed / CartesianInertial` 三种输入坐标，迁移时按你的数据源选择并保留 `Transforms.computeIcrfToFixedMatrix` 的惯性系转换。

### 迁移工作量
- 低难度部分（直接照搬）：轨道 `SampledPositionProperty`、轨迹 `PathGraphics`、姿态 `SampledProperty(Quaternion)`、Clock 播放。
- 中等难度部分：四种坐标轴 orientation 计算（LVLH/ICRF 需要数学转换，但算法已是现成）。
- 视具体需求：传感器视锥/足迹、不确定椭圆体、太阳、赤经赤纬网格 —— 组件多但 API 明确，按需取舍。

> 结论：**完全可以在 Vue + Cesium 项目里复刻这套卫星轨道/姿态/多坐标系轴向的动态可视化**，主要工作是“组件壳”从 Resium 换成 vue-cesium/原生 cesium，核心 Cesium API 与算法无需改动。