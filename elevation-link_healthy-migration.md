# link\_healthy 判定方式迁移文档（前端实时计算，不注入异常）

> 目标：把 `Server → Grafana 折线图` 的「链路健康」判定迁移到你自己的 Vue + 原生 Cesium 项目中，
> 改为**前端实时计算** `link_healthy`，以驱动"通信中"的显示/动画。
> 明确范围：
>
> * **不需要**后端模拟注入的异常（`comm_anomaly` 强置 0 的逻辑）；
>
> * **不涉及**动画的具体样式（属你新项目的工作），本文只讲**判定方式**。

***

## 一、计算的本质：`link_healthy` 是纯几何量

`link_healthy`（0/100）只由一件事决定：**卫星相对地面站的仰角是否 ≥ 阈值（5°）**。

输入只需要两组三维位置，全部是前端 Cesium 里已有的数据：

| 输入                  | 含义              | 前端来源                                                 |
| ------------------- | --------------- | ---------------------------------------------------- |
| `satEcef`           | 卫星在地固系(ECEF)的位置 | `sampledPosition.getValue(clock.currentTime)`（轨道）    |
| `gsEcef`            | 地面站在 ECEF 的位置   | 由 GS 的经纬高换算（`Cartesian3.fromDegrees(lon, lat, alt)`） |
| `LINK_MASK_DEG = 5` | 健康链路最小仰角（度）     | 你的常量                                                 |

因此**无需任何后端接口**，前端就能在每一帧实时算出 `link_healthy`，并据此切换通信动画。

***

## 二、原始源码：计算位置与对应函数

仓库里 `link_healthy` 的后端实现在：
[`mockup-digital-twin/src/server.ts`](file:///workspace/mockup-digital-twin/src/server.ts)

| 函数                                        | 行号                                                                                   | 作用                                      |
| ----------------------------------------- | ------------------------------------------------------------------------------------ | --------------------------------------- |
| `app.get('/api/link-status')`             | [server.ts L1045](file:///workspace/mockup-digital-twin/src/server.ts#L1045)         | 供 Grafana 面板查询 `link_healthy` 的 HTTP 接口 |
| `handleLinkStatus` → `generateLinkStatus` | [server.ts L775](file:///workspace/mockup-digital-twin/src/server.ts#L775)           | 取点并发给 `findAnomalyWindow` 注入异常后返回       |
| `generateLinkStatus(fromMs,toMs)`         | [server.ts L775-L789](file:///workspace/mockup-digital-twin/src/server.ts#L775-L789) | **去掉异常后**就是"纯几何的 healthy 序列"            |
| `computeLinkHealthPoints(fromMs,toMs)`    | [server.ts L682-L722](file:///workspace/mockup-digital-twin/src/server.ts#L682-L722) | **核心判定函数**（下文详述）                        |
| `llaToEcef(lonDeg,latDeg,altM)`           | [server.ts L671](file:///workspace/mockup-digital-twin/src/server.ts#L671)           | 经纬高 → ECEF（自带 WGS84 求大地平面法线）            |
| `getScenario3AnchorMs()`                  | [server.ts L369](file:///workspace/mockup-digital-twin/src/server.ts#L369)           | 稳定轨道锚点（保证各次请求轨道同相位）                     |
| `SCENARIO3_GS`                            | [server.ts L360-L363](file:///workspace/mockup-digital-twin/src/server.ts#L360-L363) | 地面站定义：`纬38.72 经-9.14 高95m`              |
| `generateCircularOrbit(...)`              | [server.ts L393](file:///workspace/mockup-digital-twin/src/server.ts#L393)           | 生成卫星轨道（`高550km 倾角53°`）                  |

### 核心判定：`computeLinkHealthPoints`（[server.ts L682-L722](file:///workspace/mockup-digital-twin/src/server.ts#L682-L722)）

```ts
LINK_MASK_DEG = 5;        // 最小健康仰角(度)        —— L682
LINK_HEALTH_STEP_S = 30;  // 每 30 秒一个点         —— L684

// 每个轨道点 p：
gsEcef = llaToEcef(gs.longitude, gs.latitude, gs.altitude);   // 地面站 ECEF
gsMag  = |gsEcef|;
n      = gsEcef / gsMag;            // 地面站"天顶"径向单位向量（L706）
satEcef= llaToEcef(p.longitude, p.latitude, p.altitude);       // 卫星 ECEF
v      = satEcef - gsEcef;          // 视线向量（L712）
dot    = (v·n) / |v|;               // 视线与天顶夹角的余弦（L714）
elevDeg= asin(clamp(dot,-1,1)) * 180/PI;   // 仰角(度)（L715）
link_healthy = elevDeg >= 5 ? 100 : 0;     // 判定（L719）
```

> 说明：后端这里把「地面站地心径向」`n` 当作天顶近似。Cesium 前端有更精确的做法
> （见下文第四节），方向一致但更规范。

### Grafana 侧（非本插件，仅供参考）

「Contact Windows」是一个标准 Grafana `timeseries` 面板，位于
[scenario3.json / scenario5.json L270](file:///workspace/grafana-server/provisioning/dashboards/scenario3.json#L270)，
查询 `/api/link-status` + `/api/link-elevation` 画折线。**与 Cesium 无关，迁移时不涉及。**

***

## 三、迁移目标：前端纯几何实时计算（不注入异常）

把 `computeLinkHealthPoints` 变成 Cesium 每帧判定。核心公式不变，只把"后端逐点批算"换成"前端逐帧单点计算"。

### 判定函数（可直接放进你的工具模块）

```ts
import * as Cesium from 'cesium';

// 健康链路最小仰角，度
export const LINK_MASK_DEG = 5;

/**
 * 前端实时判定链路是否健康。
 * @param satPosition  Cesium Cartesian3 卫星 ECEF 位置（可用 sampledPos.getValue(clockTime)）
 * @param gsCartesian3 地面站 Cartesian3 位置（Cartesian3.fromDegrees(lon,lat,alt)）
 * @returns 通讯中为 true（link_healthy === 100），否则 false
 */
export function isLinkHealthy(satPosition: Cesium.Cartesian3, gsPosition: Cesium.Cartesian3): boolean {
  // 视线向量
  const v = Cesium.Cartesian3.subtract(satPosition, gsPosition, new Cesium.Cartesian3());
  // 用 WGS84 大地面法线作为"天顶"（比后端"地心径向"更准）
  const up = Cesium.Ellipsoid.WGS84.geodeticSurfaceNormal(gsPosition, new Cesium.Cartesian3());
  const cosEl = Cesium.Cartesian3.dot(Cesium.Cartesian3.normalize(v, new Cesium.Cartesian3()), up);
  const elevDeg = Math.asin(Math.max(-1, Math.min(1, cosEl))) * 180 / Math.PI;
  return elevDeg >= LINK_MASK_DEG;
}
```

### 在 Cesium 实体里用 `CallbackProperty` 接入（随时间联动）

```ts
const satPos  = new Cesium.SampledPositionProperty();   // 你的轨道属性（已采样）
const gsPos   = Cesium.Cartesian3.fromDegrees(gsLon, gsLat, gsAlt);

// 通信动画实体：show 用回调，每帧根据当前时钟判定
viewer.entities.add({
  id: `link-${gsId}-${satId}`,
  polyline: {
    positions: new Cesium.CallbackProperty(function (/*time, result*/) {
      // 骨架：用当前时钟取卫星位置（卫星位置即使为空，也拦截）
      const curSat = satPos.getValue(viewer.clock.currentTime) as Cesium.Cartesian3 | undefined;
      return curSat && isLinkHealthy(curSat, gsPos) ? [curSat, gsPos] : [];
    }, false),
    width: 2,
    // 材质/样式（脉冲、辉光等）由你新项目决定，此处留空
  },
});
```

> 用 `positions→[]` 表示"不通信时无任何实体"，比仅切换 `show` 更能避免空点渲染问题。

### 与后端判定的差异提醒（不是 bug）

| 项目   | 后端原实现               | 前端迁移建议                                 |
| ---- | ------------------- | -------------------------------------- |
| 天顶方向 | 地面站地心径向 `n`         | WGS84 大地面法线 `up`（更准确）                  |
| 时间采样 | 每 30s 一点，Grafana 插值 | 每个 Cesium frame 实时，无插值、天然连续            |
| 异常注入 | 第 2 个接触窗中 1/3 强置 0  | **不做**（按你的要求）                          |
| 输入同步 | 后端轨道锚点 `anchor`     | 前端直接用同一 `SampledPositionProperty`，自动同步 |

***

## 四、参考文献里可直接复用的前端仰角函数

仓库插件里已经有一个**前端 Cesium 版**的方位/仰角计算：`ecefDirToAzEl`
（[`totalMapProjection.ts L30-L50`](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/utils/totalMapProjection.ts#L30-L50)），
它正是用 `geodeticSurfaceNormal(observerPos)` 当地平为天顶，几何上与你要的"仰角"一致。
但其焦点是方位角，且已随插件打包。**跨项目迁移时建议**：参照它写法把 `isLinkHealthy` 独立成你自己的工具文件，
避免携带 Resium/React 依赖。

***

## 五、迁移到此为止的清单

1. **判定**：`isLinkHealthy(satPos, gsPos)`（上节函数）放进你的 `utils/`。
2. **输入**：卫星 `SampledPositionProperty` + 地面站 `Cartesian3`。
3. **接入**：一条 `CallbackProperty` 通信链路实体，`positions` 返回「健康→两节点 / 非健康→\[]」。
4. **常量**：`LINK_MASK_DEG = 5`。
5. **（可选）辅助**：若仰角显示也需要，可用 `geodeticSurfaceNormal` + `dot` 计算并缓存。

> 动画材质的具体样式、是否需要脉冲/辉光等，均是你的新面板工作，本文不涉及。

