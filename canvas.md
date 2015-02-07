The [`canvas`](https://github.com/figure-io/chart-metadata-terms) (i.e., the available area in which to draw chart elements and encode data values) specification stipulates the [matrix diagram](https://github.com/figure-io/polymer-matrix-diagram) layout.

``` javascript
var spec = {
	...,
	'canvas': {
		'width': null,
		'height': null,
		'padding': {
			'left': null,
			'right': null,
			'top': null,
			'bottom': null
		}
	},
	...
};
```

### width

The canvas `width` (in pixels). The `width` should be either a positive `integer` or `null`. If `null`, the diagram generator should either calculate the width based on parent container dimensions or use a default value. 

``` javascript
spec.canvas.width = 600; // px
```


### height

The canvas `height` (in pixels). The `height` should be either a positive `integer` or `null`. If `null`, the diagram generator should either calculate the height based on parent container dimensions or use a default value. 

``` javascript
spec.canvas.height = 400; // px
```


### padding

The canvas `padding`. Padding comprises a set of values defining distances between the canvas edge and graphical elements. All values should either be positive `integers` or `null`. If `null`, the diagram generator should either use default values or compute based on existence of labels, legends, and other chart elements.


#### padding.left

Left canvas padding. If `null`, value should be determined by diagram generator based on row name length, y-label position, and the existence of other chart elements.

``` javascript
spec.anvas.padding.left = 40; // px
```


#### padding.right

Right canvas padding. If `null`, value should be determined by diagram generator.

``` javascript
spec.canvas.padding.right = 10; // px
```

#### padding.top

Top canvas padding. If `null`, value should be determined by diagram generator based on column name length, x-label position, and the existence of other chart elements.

``` javascript
spec.canvas.padding.top = 80; // px
```


#### padding.bottom

Bottom canvas padding. If `null`, value should be determined by diagram generator based on legend entries and the existence of other chart elements.

``` javascript
spec.canvas.padding.bottom = 100; // px
```
