The [axes](https://github.com/figure-io/chart-metadata-terms) specification defines the [matrix diagram](https://github.com/figure-io/polymer-matrix-diagram) axes.

``` javascript
var spec = {
	...,
	axes: {
		'x': {...},
		'y': {...}
	},
	...
};
```

The specification includes 2 axes: `x` and `y`.

---
## x

The x-axis specification defines reference data required for interpreting column data.

``` javascript
var spec = {
	...,
	'axes': {
		'x': {
			'scale': '...',
			'label': '...'
		},
		...
	},
	...
};

var x = spec.axes.x;
```


<a name="x-scale"></a>
### x.scale

Specifies the `name` of the corresponding scale. If canonical scale names are used, then the scale `name` would be `x`.

``` javascript
x.scale = 'x';
```


<a name="x-label"></a>
### x.label

Specifies an axis `label` required for interpreting column data. The `label` value must be a `string`.

``` javascript
x.label = 'columns';
```




---
## y

The y-axis specification defines reference data required for interpreting row data.

``` javascript
var spec = {
	...,
	'axes': {
		...,
		'y': {
			'scale': '...',
			'label': '...'
		}
	},
	...
};

var y = spec.axes.y;
```


<a name="y-scale"></a>
### y.scale

Specifies the `name` of the corresponding scale. If canonical scale names are used, then the scale `name` would be `y`.

``` javascript
y.scale = 'y';
```


<a name="y-label"></a>
### y.label

Specifies an axis `label` required for interpreting row data. The `label` value must be a `string`.

``` javascript
y.label = 'rows';
```