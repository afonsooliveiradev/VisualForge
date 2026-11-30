# Component API Reference

This reference describes the current `@visualforge/react` workspace API in VisualForge `v0.1.0-alpha.0`. The package is not published to npm. Examples assume code running inside this repository's npm workspace.

## Imports

```tsx
import {
  KpiCard, BarChart, LineChart, AreaChart, DonutChart, StackedBarChart, ScatterChart, GaugeChart,
} from '@visualforge/react';
import type {
  KpiCardProps, ChartDataPoint, BarChartProps, LineChartProps,
  AreaChartProps, DonutDataPoint, DonutChartProps,
  StackedBarDataPoint, StackedBarSeries, StackedBarChartProps,
  ScatterDataPoint, ScatterChartProps,
  GaugeChartProps,
} from '@visualforge/react';
```

## KpiCard

| Prop | Type | Required | Default |
| --- | --- | --- | --- |
| `title` | `string` | Yes | - |
| `value` | `string \| number` | Yes | - |
| `change` | `string` | No | Not displayed |
| `description` | `string` | No | Not displayed |
| `accentColor` | `string` | No | `#22D3EE` |

```tsx
<KpiCard title="Revenue" value="$128,450" change="+12.8%" description="This month" />
```

`change` and `description` are shown only when their values are truthy. `accentColor` controls the change text color.

## Shared data type for BarChart, LineChart, and AreaChart

```ts
interface ChartDataPoint {
  name: string;
  value: number;
}
```

All three components require `data: ChartDataPoint[]` and accept optional `height?: number` (default `280`) and `color?: string`.

| Component | Default color | Empty array behavior |
| --- | --- | --- |
| `BarChart` | `#2563EB` | No explicit empty-state message |
| `LineChart` | `#22D3EE` | No explicit empty-state message |
| `AreaChart` | `#22D3EE` | Displays `No data available` |

```tsx
const monthly = [
  { name: 'Jan', value: 42 },
  { name: 'Feb', value: 58 },
];

<BarChart data={monthly} height={300} />
<LineChart data={monthly} color="#34D399" />
<AreaChart data={monthly} />
```

These charts use Recharts `ResponsiveContainer` and need a parent with usable width.

## DonutChart

```ts
interface DonutDataPoint {
  name: string;
  value: number;
}
```

| Prop | Type | Required | Default |
| --- | --- | --- | --- |
| `data` | `DonutDataPoint[]` | Yes | - |
| `height` | `number` | No | `280` |
| `colors` | `string[]` | No | Six built-in colors |
| `showLegend` | `boolean` | No | `true` |

```tsx
<DonutChart
  data={[{ name: 'Products', value: 65 }, { name: 'Services', value: 35 }]}
  showLegend={true}
/>
```

Only finite values greater than zero are included. If no valid values remain, the component displays `No data available`. When the provided `colors` array is empty, built-in colors are used.

## StackedBarChart

```ts
interface StackedBarDataPoint {
  name: string;
  [key: string]: string | number;
}

interface StackedBarSeries {
  dataKey: string;
  name?: string;
  color?: string;
}
```

| Prop | Type | Required | Default |
| --- | --- | --- | --- |
| `data` | `StackedBarDataPoint[]` | Yes | - |
| `series` | `StackedBarSeries[]` | Yes | - |
| `height` | `number` | No | `280` |

```tsx
<StackedBarChart
  data={[
    { name: 'Jan', online: 30, offline: 12 },
    { name: 'Feb', online: 42, offline: 18 },
  ]}
  series={[
    { dataKey: 'online', name: 'Online', color: '#2563EB' },
    { dataKey: 'offline', name: 'Offline', color: '#22D3EE' },
  ]}
/>
```

Each `series[].dataKey` should match a numeric field in the data. All series use the same stack group (`total`). If `data` or `series` is empty, the component displays `No data available`.

## ScatterChart

Displays relationships between numeric X and Y values.

### Data type

```ts
interface ScatterDataPoint {
  x: number;
  y: number;
  name?: string;
}
```

### Props

| Prop | Type | Required | Default |
| --- | --- | --- | --- |
| `data` | `ScatterDataPoint[]` | Yes | - |
| `height` | `number` | No | `280` |
| `color` | `string` | No | `#22D3EE` |
| `accessibilityLabel` | `string` | No | `"Scatter chart"` |
| `accessibilityDescription` | `string` | No | Not defined |

### Example

```tsx
<ScatterChart
  data={[
    { x: 10, y: 20, name: "A" },
    { x: 30, y: 40, name: "B" },
  ]}
  accessibilityLabel="Sales correlation"
  accessibilityDescription="Relationship between numeric measures"
/>
```

### Behavior

The component filters data before rendering. Tests confirm that non-finite coordinates are excluded in the evaluated scenarios.

If no valid points remain, the component displays `No data available`.

The chart supports an accessible label and an optional accessibility description.

It uses Recharts `ResponsiveContainer`, so its parent must provide usable width.

## GaugeChart

Displays progress toward a target using a semicircular gauge.

| Prop | Type | Required | Default |
| --- | --- | --- | --- |
| `value` | `number` | Yes | — |
| `min` | `number` | No | `0` |
| `max` | `number` | No | `100` |
| `label` | `string` | No | Not displayed |
| `color` | `string` | No | `#22D3EE` |
| `trackColor` | `string` | No | `#334155` |
| `height` | `number` | No | `240` |
| `accessibilityLabel` | `string` | No | Generated from the label, value and range |
| `accessibilityDescription` | `string` | No | Not defined |

```tsx
<GaugeChart
  value={76}
  min={0}
  max={100}
  label="Goal achieved"
  accessibilityLabel="Goal achievement"
  accessibilityDescription="76 percent of the goal achieved"
/>
```

The displayed percentage is calculated from the configured range.
Values outside the range are clamped for the visual calculation.
The component displays an empty state when the value or range
is not finite, or when `max` is not greater than `min`.

The component uses `ResponsiveContainer`; its parent must
provide usable width.

## Current alpha limitations

- The package remains private and is not published to npm. Its exports reference compiled JavaScript and TypeScript declarations in `dist`.
- Empty-state behavior is not yet consistent across all chart types.
- Data validation is limited; callers should supply correctly typed and meaningful data.
- The chart implementations currently expose a small set of customization props.
