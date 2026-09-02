# 时间轴功能迁移文档（Cesium 原生 Timeline + 越界检测）

> 目标：把本项目中与 Cesium 时间轴、时钟、越界检测相关的逻辑迁移到你自己的 Vue + 原生 Cesium 项目。

***

## 一、整体架构

```
Grafana timeRange (from/to)
         │
         ▼
    timestamp (JulianDate 状态)  ──────→  Clock.currentTime
         │                                    │
         │                              ┌─────┴─────────────┐
         │                              │                   │
         ▼                              ▼                   ▼
   Cesium 原生 Timeline 组件    SampledProperty.getValue()   setInterval 500ms 轮询
  (无自定义修改)                  返回 undefined → 实体消失     检测越界 → 显示 banner
```

***

## 二、项目中与时间轴相关的所有文件

| 文件                                                                                                                           | 行号          | 用途                                             |
| ---------------------------------------------------------------------------------------------------------------------------- | ----------- | ---------------------------------------------- |
| [SatelliteVisualizer.tsx](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/components/SatelliteVisualizer.tsx) | L1527-L1530 | `<Viewer>` 组件传 `timeline`/`animation` 开关       |
| 同上                                                                                                                           | L1635       | `<Clock currentTime={timestamp} />` 同步时钟       |
| 同上                                                                                                                           | L1236-L1242 | 从卫星 `availability` 设置 `dataRange`              |
| 同上                                                                                                                           | L840-L873   | `setInterval` 500ms 轮询检测越界                     |
| 同上                                                                                                                           | L1970-L2040 | 越界 banner 浮层（React 渲染）                         |
| 同上                                                                                                                           | L1577-L1580 | 调整 Timeline/Animation 的 z-index                |
| 同上                                                                                                                           | L1349-L1359 | 控制 Viewer 重建的 key 依赖                           |
| [satelliteParser.ts](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/parsers/satelliteParser.ts)              | L156-L160   | 从轨道数据生成 `TimeIntervalCollection`（availability） |

***

## 三、原始源码关键函数与位置

### 3.1 时钟同步（[L1635](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/components/SatelliteVisualizer.tsx#L1635)）

```tsx
// Resium 组件：每次 timestamp 变化时将 Cesium 时钟跳转到该时间点
{timestamp && <Clock currentTime={timestamp} />}
```

**等价的 Cesium 原生代码**：

```ts
viewer.clock.currentTime = timestamp;
```

### 3.2 数据范围设定（[L1236-L1242](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/components/SatelliteVisualizer.tsx#L1236-L1242)）

```ts
if (parsedSatellites.length > 0) {
  const firstInterval = parsedSatellites[0].availability.get(0);
  if (firstInterval) {
    // Start 1 s into the trajectory so the interpolator has a left-side
    // neighbour from the very first frame — prevents camera losing track at T=0
    setTimestamp(JulianDate.addSeconds(firstInterval.start, 1, new JulianDate()));
    setDataRange({ start: firstInterval.start, stop: firstInterval.stop });
  }
}
```

**等价的 Cesium 原生代码**（迁移时建议放在数据解析完成后）：

```ts
const start = firstInterval.start;
const stop  = firstInterval.stop;

// 可选：同步 Cesium 时钟范围，使 Timeline 组件显示正确的起止时间
viewer.clock.startTime = start;
viewer.clock.stopTime  = stop;
viewer.clock.currentTime = JulianDate.addSeconds(start, 1, new JulianDate());
viewer.clock.clockRange = Cesium.ClockRange.LOOP; // 或 CLAMPED / UNBOUNDED
viewer.clock.multiplier = 1;                       // 播放速度倍率
viewer.clock.shouldAnimate = true;
```

### 3.3 越界检测轮询（[L840-L873](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/components/SatelliteVisualizer.tsx#L840-L873)）

```ts
useEffect(() => {
  if (!isViewerReady) { setOutOfRangeReason(null); return; }

  const grafanaStart = JulianDate.fromDate(timeRange.from.toDate());
  const grafanaStop  = JulianDate.fromDate(timeRange.to.toDate());

  const check = () => {
    const viewer = viewerRef.current?.cesiumElement;
    if (!viewer) { return; }
    const now = viewer.clock.currentTime;

    // 检测是否超出 Grafana 时间选区
    const outsideGrafana =
      JulianDate.compare(now, grafanaStart) < 0 ||
      JulianDate.compare(now, grafanaStop)  > 0;
    if (outsideGrafana) { setOutOfRangeReason('grafana'); return; }

    // 检测是否超出卫星轨道数据范围
    if (dataRange) {
      const outsideData =
        JulianDate.compare(now, dataRange.start) < 0 ||
        JulianDate.compare(now, dataRange.stop)  > 0;
      if (outsideData) { setOutOfRangeReason('data'); return; }
    }

    setOutOfRangeReason(null);
  };

  check();
  const id = setInterval(check, 500);
  return () => clearInterval(id);
}, [isViewerReady, dataRange, timeRange, viewerRef]);
```

### 3.4 越界 Banner（[L1970-L2040](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/components/SatelliteVisualizer.tsx#L1970-L2040)）

```tsx
{outOfRangeReason && dataRange && (() => {
  const jumpStart  = JulianDate.addSeconds(dataRange.start, 1, new JulianDate());
  const jumpEnd    = JulianDate.addSeconds(dataRange.stop, -1, new JulianDate());
  const jumpMiddle = JulianDate.addSeconds(
    dataRange.start,
    JulianDate.secondsDifference(dataRange.stop, dataRange.start) / 2,
    new JulianDate()
  );
  const isGrafanaLimit = outOfRangeReason === 'grafana';
  return (
    <div style={{ /* 浮层样式 */ }}>
      <span>No trajectory data at this time</span>
      {isGrafanaLimit && (
        <span>Outside the Grafana time window — zoom out the time picker above to load more data</span>
      )}
      <div>
        <button onClick={() => {
          viewer.clock.shouldAnimate = false;
          if (direction !== 0) {
            viewer.clock.multiplier = direction * Math.abs(viewer.clock.multiplier);
          }
          setTimestamp(time);
        }}>
          Jump to start / middle / end
        </button>
      </div>
    </div>
  );
})()}
```

### 3.5 卫星轨道 availability 生成（[satelliteParser.ts L156-L160](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/parsers/satelliteParser.ts#L156-L160)）

```ts
const availability = new TimeIntervalCollection([
  new TimeInterval({
    start: startTime!,
    stop:  stopTime!,
  }),
]);
```

***

## 四、迁移方案：Vue + 原生 Cesium

### 4.1 示意代码

```vue
<template>
  <div ref="cesiumContainer" style="width:100%;height:100%;position:relative;">
    <div v-if="outOfRangeReason" class="out-of-range-banner">
      <span>No trajectory data at this time</span>
      <div class="banner-buttons">
        <button @click="jumpTo('start')">Jump to start</button>
        <button @click="jumpTo('middle')">Jump to middle</button>
        <button @click="jumpTo('end')">Jump to end</button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from 'vue';
import * as Cesium from 'cesium';

const cesiumContainer = ref<HTMLElement>();
let viewer: Cesium.Viewer | null = null;
let outOfRangeReason = ref<'data' | 'grafana' | null>(null);
let dataRange: { start: Cesium.JulianDate; stop: Cesium.JulianDate } | null = null;
let pollTimer: ReturnType<typeof setInterval> | null = null;

onMounted(() => {
  if (!cesiumContainer.value) return;

  viewer = new Cesium.Viewer(cesiumContainer.value, {
    animation: true,    // 显示原生 Animation 控件
    timeline: true,     // 显示原生 Timeline 控件
    // 其他选项...
  });

  // 可选：时间轴数据加载完成后同步时钟
  function onDataLoaded(start: Cesium.JulianDate, stop: Cesium.JulianDate) {
    dataRange = { start, stop };
    viewer!.clock.startTime = start;
    viewer!.clock.stopTime  = stop;
    viewer!.clock.currentTime = Cesium.JulianDate.addSeconds(start, 1, new Cesium.JulianDate());
    viewer!.clock.clockRange = Cesium.ClockRange.LOOP;
    viewer!.clock.multiplier = 1;
    viewer!.clock.shouldAnimate = true;
  }

  // 启动越界轮询
  startOutOfRangePolling();
});

onBeforeUnmount(() => {
  if (pollTimer) clearInterval(pollTimer);
  if (viewer) viewer.destroy();
});

// 越界检测（迁移自 L840-L873）
function startOutOfRangePolling() {
  pollTimer = setInterval(() => {
    if (!viewer || !dataRange) return;
    const now = viewer.clock.currentTime;

    const outsideData =
      Cesium.JulianDate.compare(now, dataRange.start) < 0 ||
      Cesium.JulianDate.compare(now, dataRange.stop)  > 0;

    outOfRangeReason.value = outsideData ? 'data' : null;
  }, 500);
}

// 跳转按钮（迁移自 L2008-L2024）
function jumpTo(position: 'start' | 'middle' | 'end') {
  if (!viewer || !dataRange) return;
  let target: Cesium.JulianDate;
  if (position === 'start') {
    target = Cesium.JulianDate.addSeconds(dataRange.start, 1, new Cesium.JulianDate());
  } else if (position === 'end') {
    target = Cesium.JulianDate.addSeconds(dataRange.stop, -1, new Cesium.JulianDate());
  } else {
    const mid = Cesium.JulianDate.secondsDifference(dataRange.stop, dataRange.start) / 2;
    target = Cesium.JulianDate.addSeconds(dataRange.start, mid, new Cesium.JulianDate());
  }
  viewer.clock.shouldAnimate = false;
  viewer.clock.currentTime = target;
  outOfRangeReason.value = null;
}
</script>

<style scoped>
.out-of-range-banner {
  position: absolute;
  bottom: 70px;
  left: 50%;
  transform: translateX(-50%);
  background: rgba(20,20,28,0.93);
  border: 1px solid rgba(255,255,255,0.18);
  border-radius: 10px;
  padding: 12px 18px;
  z-index: 50;
  color: rgba(255,255,255,0.75);
  font-size: 13px;
  text-align: center;
}
.banner-buttons { display: flex; gap: 8px; margin-top: 10px; }
.banner-buttons button {
  padding: 6px 12px;
  background: rgba(255,255,255,0.08);
  color: rgba(255,255,255,0.85);
  border: 1px solid rgba(255,255,255,0.2);
  border-radius: 6px;
  font-size: 12px;
  cursor: pointer;
}
</style>
```

### 4.2 迁移时需要注意的差异

| 项目                    | 原项目（Resium+React）                         | 你的项目（Vue+原生Cesium）                                          |
| --------------------- | ----------------------------------------- | ----------------------------------------------------------- |
| Timeline/Animation 组件 | Resium `<Viewer timeline animation>` 自动创建 | `new Cesium.Viewer({ timeline:true, animation:true })` 自动创建 |
| 时钟同步                  | `<Clock currentTime={timestamp} />`       | `viewer.clock.currentTime = timestamp`                      |
| 越界检测                  | React state + `setInterval`               | Vue `ref` + `setInterval`                                   |
| z-index 调整            | `viewer.timeline.container.style.zIndex`  | 同样可用，直接操作 DOM                                               |
| 时钟范围                  | 未显式设置 `startTime`/`stopTime`              | 建议显式设置，让 Timeline 显示正确的范围                                   |
| 重建 Viewer             | React key 驱动                              | 手动 `destroy()` + 重新 `new Viewer()`                          |

### 4.3 时钟范围配置建议

Cesium 的 `Clock` 有三档 `clockRange` 可选（迁移时按需设置）：

| 选项                     | 行为                                 | 适用场景     |
| ---------------------- | ---------------------------------- | -------- |
| `ClockRange.LOOP`      | 播到 `stopTime` 后回到 `startTime` 循环   | 默认推荐     |
| `ClockRange.CLAMPED`   | 播到 `stopTime` 后停止                  | 演示/一次性播放 |
| `ClockRange.UNBOUNDED` | 不受 `startTime`/`stopTime` 限制，可继续向前 | 实时数据流    |

### 4.4 关键常量

| 常量              | 值               | 来源                                                                                                               |
| --------------- | --------------- | ---------------------------------------------------------------------------------------------------------------- |
| 越界轮询间隔          | 500ms           | [L871](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/components/SatelliteVisualizer.tsx#L871)   |
| 初始时间偏移（加 1s）    | 防止插值器在 T=0 无左邻点 | [L1241](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/components/SatelliteVisualizer.tsx#L1241) |
| 跳转「end」偏移（减 1s） | 同上              | [L1973](file:///workspace/grafana-plugins/3d-orbit-attitude-plugin/src/components/SatelliteVisualizer.tsx#L1973) |

***

## 五、迁移清单

1. **创建 Viewer**：`new Cesium.Viewer(container, { timeline: true, animation: true })`，原生 Timeline/Animation 自动就绪。
2. **数据加载后**：设置 `viewer.clock.startTime / stopTime / currentTime / clockRange / multiplier`。
3. **越界轮询**：`setInterval(500ms)` 检测 `clock.currentTime` 是否在 `dataRange` 外，驱动 Vue `ref` 显示/隐藏 banner。
4. **越界 Banner**：Vue 条件渲染，提供「跳转到开始/中间/结束」按钮。
5. **销毁时**：`clearInterval` + `viewer.destroy()`，避免内存泄漏。
6. **（可选）** 调整 `viewer.timeline.container.style.zIndex` 避免被其他 UI 覆盖。

