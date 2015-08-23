# Attributes

# Options

Name | Type | Default | Description
---- | ---- | ------- | ------------
`lineMode` | String | "linear" | Sets the line interpolation mode for all series with the type `line` and `area`. Possible modes are "linear", "step-before", "step-after", "basis", "basis-open", "basis-closed", "bundle", "cardinal" (most popular smooth interpolation), "cardinal-open", "cadinal-closed" and "monotone".
`tension` | Number ∈ (0, 1] | 0.7 | Sets the default tension for cardinal interpolations (`1` equals linear). (See issue #44 about that.)
`drawLegend` | Boolean |  true | Enables/disables the displaying of the chart's legend.
`drawDots` | Boolean | true | Enables/disables the drawing of dots for data points for all series with the type `line` and `area`.
`hideOverflow` | Boolean | false | Shows/hides the overflowing data of the chart area; clips the data in the chart area to avoid displaying negative values for certain lineModes (e.g. cardinal) or when zooming is enabled if set to `true`. (See issue #120 about that.)
`columnsHGap` | Number ∈ [0, ∞) | 5 | Sets the space between two columns in pixels for all series with the type `column`.