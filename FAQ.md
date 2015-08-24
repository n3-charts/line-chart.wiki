#### Using n3-line-charts in a grid with Twitter Bootstrap

The height attribute needs to be set manually to display and resize the chart properly. [Here](http://embed.plnkr.co/nxFt1XnkJVa0dtoNA8J8/preview) is an example.

```html
<div class="row">
    <div class="col-md-3">
        <linechart data="data" options="options" height="300"></linechart>
    </div>
</div>
```
