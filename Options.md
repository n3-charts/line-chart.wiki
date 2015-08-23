# Options

```html
<linechart options="options"></linechart>

<script>
  ...
  $scope.options = {
    optName: "optValue"
  }
</script>
```

Name | Type | Default | Description
---- | ---- | ------- | ------------
`lineMode` | String | "linear" | Sets the line interpolation mode for all series with the type `line` and `area`. Possible modes are "linear", "step-before", "step-after", "basis", "basis-open", "basis-closed", "bundle", "cardinal" (most popular smooth interpolation), "cardinal-open", "cadinal-closed" and "monotone".
`tension` | Number ∈ (0, 1] | 0.7 | Sets the default tension for cardinal interpolations (`1` equals linear). (See issue #44 about that.)
`drawLegend` | Boolean |  true | Enables/disables the displaying of the chart's legend.
`drawDots` | Boolean | true | Enables/disables the drawing of dots for data points for all series with the type `line` and `area`.
`hideOverflow` | Boolean | false | Shows/hides the overflowing data of the chart area; clips the data in the chart area to avoid displaying negative values for certain lineModes (e.g. cardinal) or when zooming is enabled if set to `true`. (See issue #120 about that.)
`columnsHGap` | Number | 5 | Sets the space between two columns in pixels for all series with the type `column`.

# Attributes

```html
<linechart attr-name="attr-value"></linechart>
```

Name | Type | Default | Description
---- | ---- | ------- | ------------
`width` | Number | auto | The chart tries to infer its width regarding its parent element. If this fails for some reasons (parent element is not visible), please use this attribute!
`height` | Number | auto | The chart tries to infer its height regarding its parent element. If this fails for some reasons (parent element is not visible), please use this attribute!
`mode` | String | "" | The mode can be set to `thumbnail`. If so, the chart will take as much space as it can, and it will only display the series. No axes, no legend, no tooltips. Furthermore, the lines or areas will be drawn without dots. This is convenient for sparklines.

# Events

```html
<linechart event-name="eventHandler"></linechart>

<script>
  ...
  $scope.eventHandler = function(d, i) { ... }
</script>
```

Name | Description
---- | ------------
`on-click` | The event handler for a `click` event triggers when the mouse clicks on a `dot` or `column` of the chart in tooltip mode `none` or `axes`.
`on-hover` | The event handler for a `hover` event triggers when the mouse hovers over a `dot` or `column` of the chart in tooltip mode `none` or `axes`.
`on-focus` | The event handler for a `focus` event triggers when the mouse hovers over the chart in tooltip mode `scrubber`.
`on-toggle` | The event handler for a `toggle` event triggers when a series changes its visibility.

## Click

```js
$scope.onClick = function(d, i){
  console.log(d, i);
}
```

```html
<linechart data="data" options="options" on-click="onClick"></linechart>
```

## Hover

```js
$scope.onHover = function(d, i){
  console.log(d, i);
}
```

```html
<linechart data="data" options="options" on-hover="onHover"></linechart>
```

## Focus

```js
$scope.onFocus = function(d, i, position){
  console.log(d, i, position);
}
```

```html
<linechart data="data" options="options" on-focus="onFocus"></linechart>
```

## Toggle

```js
$scope.onToggle = function(d, i, visible){
  console.log(d, i, visible);
}
```

```html
<linechart data="data" options="options" on-toggle="onToggle"></linechart>
```