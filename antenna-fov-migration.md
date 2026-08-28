# Antenna FOV（天线视场）/ 传感器视锥 — 迁移说明

> 来源仓库：`grafana-plugins/3d-orbit-attitude-plugin`。目标项目：**原生 Cesium**。

## 一、结论

**完全可以迁移。** 该功能本质是一个「跟随卫星姿态旋转的视锥 + 两个面投影」：

* **蓝色圆锥**：沿传感器 **+Z** 方向从卫星出发的视场锥（默认青色，即蓝色圆锥）；

* **地球表面投影**（footprint）：锥体与 WGS84 椭球求交得到的可见覆盖多边形；

* **地球外 / 天球投影**：锥体继续向外投影到天球上的多边形（表示指向天空的覆盖范围）。

核心算法（锥网格生成、椭球射线求交、天球投影）都是**纯 Cesium 数学 + 少量工具函数**，无 React/Resium 依赖，可直接平移到原生 Cesium。

***

## 二、功能拆解

| 子功能        | 显示方式                  | 关键算法                                                 | Cesium 渲染 API                                                              |
| ---------- | --------------------- | ---------------------------------------------------- | -------------------------------------------------------------------------- |
| ① 视锥（蓝色圆锥） | 沿传感器 +Z 方向的钢丝锥 / 半透明锥 | `generateConeMesh`（线框）/ `generateSolidConeMesh`（三角面） | 实体 `.polyline`（`positions = CallbackProperty`）或 每个三角面一个实体 `.polygon`       |
| ② 地球表面足迹   | 地表上的覆盖多边形（带描边）        | `computeFOVFootprint`（射线–椭球求交）                       | 实体 `.polygon`（`hierarchy = CallbackProperty(PolygonHierarchy)`，`height=0`） |
| ③ 天球投影     | 天球上的覆盖多边形 + 标签        | `computeFOVCelestialProjection`（按方向放大到天球半径）          | 实体 `.polygon` + `.label`                                                   |

> 三者共用同一姿态来源：`传感器世界四元数 = 卫星姿态(orient) × 传感器体轴四元数(orientation)`，所以锥体会随卫星姿态实时转动。

***

## 三、信息输入来源（数据结构）

传感器数据位于数据帧元数据 `meta.custom.sensors`（数组），由 `parseSensors` 解析为：

| 字段            | 类型                 | 说明                                   |
| ------------- | ------------------ | ------------------------------------ |
| `id`          | string             | 传感器唯一标识                              |
| `name`        | string             | 显示名称（如 "Antenna"）                    |
| `fov`         | number             | 视场角（度），渲染时取半角 `fov/2`                |
| `orientation` | { qx, qy, qz, qw } | **相对卫星本体系**的传感器指向四元数（视锥 +Z 方向由此决定）   |
| `color`       | string(可选)         | 十六进制颜色，缺省用调色板 `SENSOR_COLORS[0]`（青色） |

**运行期还依赖卫星的两个属性**（上一份文档已覆盖）：

* `satellite.position`（`SampledPositionProperty`，取锥顶点）

* `satellite.orientation`（`SampledProperty(Quaternion)`，提供卫星姿态）

锥长非固定：用 `getScaledLength(50, viewer, satPos)` 按相机距离换算，保证屏幕上的视锥大小近似恒定。

***

## 四、需要迁移的文件清单

| 顺序 | 文件                                                  | 用途                                                                                              | 迁移方式                                                                                                                    |
| -- | --------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| 1  | `src/utils/sensorCone.ts`                           | 锥体网格生成：`generateConeMesh`（线框）、`generateSolidConeMesh`（三角面）、`SENSOR_COLORS` 调色板                  | **整文件照搬**（纯 Cesium 数学，无框架依赖）                                                                                            |
| 2  | `src/utils/projections.ts`                          | `computeFOVFootprint`（地表求交）、`computeFOVCelestialProjection`（天球投影）、`createDummyPolygonHierarchy` | **整文件照搬**（其中 `computeVisibilityLoS` 若不需要可删除）                                                                            |
| 3  | `src/types/sensorTypes.ts`                          | 类型定义 `SensorDefinition`、`SensorOrientation`                                                     | 照搬或改为自己的 TS/JS 类型                                                                                                       |
| 4  | `src/utils/cameraScaling.ts`                        | `getScaledLength`（锥长随相机距离缩放）                                                                    | 照搬                                                                                                                      |
| 5  | `src/utils/colorHelpers.ts`                         | `hexToRgb`（把自定义 hex 色转成 RGB）                                                                    | 照搬                                                                                                                      |
| 6  | `src/parsers/sensorParser.ts`                       | `parseSensors`（从数据解析传感器，含校验）                                                                    | 照搬（若数据来自自己 API，可保留校验逻辑）                                                                                                 |
| 7  | `src/components/entities/CesiumEntityRenderers.tsx` | **核心渲染组件** **`SensorVisualizationRenderer`**                                                    | **需改写**：把 Resium 的 `<Entity>/<PolylineGraphics>/<PolygonGraphics>` 换成原生 `viewer.entities.add({ polyline/polygon/... })` |

> 其中 1–6 均为纯逻辑/数学，可直接复制；只有 7 的渲染壳需从 Resium 组件改写为原生 Cesium 命令式调用。

***

## 五、核心逻辑与 Cesium API

### 1. 传感器世界姿态（锥方向来源）

```
q_sensor_world = Quaternion.multiply(satellite.orientation(orient), sensorBodyQuat(qx,qy,qz,qw))
rotMatrix      = Matrix3.fromQuaternion(q_sensor_world)
sensorDir      = Matrix3.multiplyByVector(rotMatrix, [0, 0, 1])   // 传感器 +Z = 锥轴
```

* API：`Quaternion.multiply`、`Matrix3.fromQuaternion`、`Matrix3.multiplyByVector`

### 2. 蓝色圆锥（视锥）

* 线框模式：`.polyline.positions = new CallbackProperty((time)=>{ pos, dir, fov, coneLen → generateConeMesh() }, false)`，`material` 用锥体颜色，`arcType: NONE`

* 半透明模式：把 `generateSolidConeMesh` 返回的三角面逐一渲染为 `.polygon`（`PolygonHierarchy`，透明材质）

* API：`CallbackProperty(fn,false)`、`PolygonHierarchy`、`Color.fromBytes`、`ArcType.NONE`

### 3. 地球表面足迹

* `.polygon.hierarchy = new CallbackProperty((time)=> new PolygonHierarchy(computeFOVFootprint(pos, q_sensor_world, fov/2)), false)`

* 内部用 `Ray` + `IntersectionTests.rayEllipsoid(ray, Ellipsoid.WGS84)` 求交，并沿 `geodeticSurfaceNormal` 抬升 100m 防 z-fighting；部分命中时在 horizon 过渡处加密射线（自适应细分）

* API：`Ray`、`IntersectionTests.rayEllipsoid`、`Ray.getPoint`、`Ellipsoid.WGS84.geodeticSurfaceNormal`、`PolygonHierarchy`

* 未命中地表时用 `createDummyPolygonHierarchy()` 兜底，避免 Cesium 渲染空多边形报错

### 4. 天球投影

* `.polygon.hierarchy = CallbackProperty(...)`，用 `computeFOVCelestialProjection(pos, q_sensor_world, fov/2, Ellipsoid.WGS84.maximumRadius*100)`

* 即把锥面每条方向射线乘上天球半径长度；另加一个 `.label`（“...FOV”）

* API：`Ellipsoid.WGS84.maximumRadius`、`PolygonHierarchy`、`.label`

### 5. 锥长随相机缩放（防闪烁关键点）

* 在 `viewer.scene.postRender` 里调用 `getScaledLength(50, viewer, satPos)` 更新到缓存 ref；

* `CallbackProperty` 回调里**只读缓存**，不直接读相机距离 → 避免播放时长度振荡/抖动。

***

## 六、原生 Cesium 迁移示例（关键片段）

```js
// 每个传感器一个实体，随姿态实时更新
const sensor = parsedSensor;               // { id, name, fov, orientation:{qx..}, color }
const qSensorBody = new Cesium.Quaternion(qx, qy, qz, qw);

// ① 蓝色视锥（线框）
viewer.entities.add({
  availability: satAvailability,
  polyline: {
    positions: new Cesium.CallbackProperty((t) => {
      const pos = posProp.getValue(t), q = orientProp.getValue(t);
      if (!pos || !q) return [];
      const qWorld = Cesium.Quaternion.multiply(q, qSensorBody, new Cesium.Quaternion());
      const dir = Cesium.Matrix3.multiplyByVector(
        Cesium.Matrix3.fromQuaternion(qWorld),
        new Cesium.Cartesian3(0, 0, 1), new Cesium.Cartesian3());
      Cesium.Cartesian3.normalize(dir, dir);
      return generateConeMesh(pos, dir, sensor.fov, coneLen, 16);
    }, false),
    material: Cesium.Color.fromCssColorString(sensor.color || '#00FFFF'),
    arcType: Cesium.ArcType.NONE,
  },
});

// ② 地球表面足迹
viewer.entities.add({
  availability: satAvailability,
  polygon: {
    hierarchy: new Cesium.CallbackProperty((t) => {
      const pos = posProp.getValue(t), q = orientProp.getValue(t);
      if (!pos || !q) return createDummyPolygonHierarchy();
      const qWorld = /* 同① */;
      const pts = computeFOVFootprint(pos, qWorld, sensor.fov / 2);
      return pts.length ? new Cesium.PolygonHierarchy(pts) : createDummyPolygonHierarchy();
    }, false),
    material: Cesium.Color.fromCssColorString(sensor.color || '#00FFFF').withAlpha(0.3),
  },
});

// ③ 天球投影（同上，改用 computeFOVCelestialProjection + 天球半径）
```

***

## 七、迁移注意事项

1. **coneLen 用缓存 ref**，在 `scene.postRender` 更新，勿在 `CallbackProperty` 内读相机距离（否则播发时锥长抖动）。
2. **空数据兜底**：cone 未命中/无数据时返回空数组或 `createDummyPolygonHierarchy()`，否则 Cesium 对空 `PolygonHierarchy` 可能报错。
3. **传感器 orientation 是“相对卫星本体”的四元数**，必须与卫星姿态相乘后才得到世界姿态；不要直接当世界四元数用。
4. **fov 半角**：`computeFOVFootprint / computeFOVCelestialProjection` 接收的是 `fov/2`；而 `generateConeMesh` 内部自己会再取半角，注意别重复除以 2。
5. `computeFOVFootprint` 抬升 100m 防 z-fighting；如无地形可调小该偏移，不影响逻辑。
6. `computeVisibilityLoS`（[projections.ts L250](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/utils/projections.ts#L250)）只被部分场景使用，Footprint/锥体不依赖它，可不迁移。

***

## 八、所需文件核对（复制清单）

* [x] `src/utils/sensorCone.ts`（锥网格 + 调色板）

* [x] `src/utils/projections.ts`（footprint + 天球投影 + 兜底）

* [x] `src/utils/cameraScaling.ts`（锥长缩放）

* [x] `src/utils/colorHelpers.ts`（hex→RGB）

* [x] `src/types/sensorTypes.ts`（类型）

* [x] `src/parsers/sensorParser.ts`（传感器解析/校验）

* [x] `src/components/entities/CesiumEntityRenderers.tsx`（`SensorVisualizationRenderer`，需改为原生 API）

（依赖的外部上下文：卫星的 `position`/`orientation` 属性、`viewer` 实例、`scene.postRender`。）

***

## 九、迁移配置：默认 FOV = 4°，半顶角 = 2°

你希望在迁移项目里**默认**使用 `fov = 4°，半顶角 = 2°`。原项目默认并没有统一默认值（每个传感器由自身 JSON 的 `fov` 决定），因此在迁移时新增一个**默认 FOV 常量**并在解析、渲染两处兜底即可。

### 1. 行为说明（迁移后默认行为）

| 数据是否带 `fov`           | 渲染使用的总视场角              | 半顶角     |
| --------------------- | ---------------------- | ------- |
| 传感器 JSON 带 `fov`      | 用数据里的 `fov`（**不覆盖数据**） | `fov/2` |
| 传感器 JSON 缺省 / 无 `fov` | 用默认 `4°`               | `2°`    |

> 设计为“**仅当数据缺省时回退到 4°**”，这样既满足你默认 2° 半顶角的需求，又保留数据原有的自定义视场。

### 2. 建议接入点（对应原生 Cesium / 你的数据解析处）

在原 `parseSensors`（或你项目自己的传感器解析里）把缺省值兜底为常量：

```js
const DEFAULT_SENSOR_FOV = 4; // 总视场角，度 → 半顶角 = 2°

function parseSensor(raw) {
  return {
    id: raw.id,
    name: raw.name,
    fov: typeof raw.fov === 'number' ? raw.fov : DEFAULT_SENSOR_FOV, // 缺省回退 4°
    orientation: { qx: raw.qx, qy: raw.qy, qz: raw.qz, qw: raw.qw },
    color: raw.color,
  };
}
```

渲染侧**无需改动半角逻辑**，继续按现有调用传入 `sensor.fov` 即可：

```js
// 锥网格：generateConeMesh 内部取半角 = fov/2 → 默认 2°
generateConeMesh(pos, dir, sensor.fov, coneLen, 16);

// 足迹 / 天球：传 fov/2（半角）
computeFOVFootprint(pos, qWorld, sensor.fov / 2);
computeFOVCelestialProjection(pos, qWorld, sensor.fov / 2, celestialRadius);
```

> 提醒（沿用第七节第 4 条）：`generateConeMesh` 内部会再取一次 `fov/2`，所以传给它是**总 fov**（`4`）；而 `computeFOVFootprint / computeFOVCelestialProjection` 直接接收**半角**（`2`）。两处口径不同，迁移时照抄此调用方式，不要自己再除以 2。

### 用 4° 时的几何参考

* 总视场 `4°`，半顶角 `2°`，`halfAngleRad ≈ 0.0349 rad`；

* 锥底半径 `baseRadius = coneLen × tan(2°) ≈ coneLen × 0.0349`，即锥长约为底半径的 **28.6 倍**（很细长的锥）。

