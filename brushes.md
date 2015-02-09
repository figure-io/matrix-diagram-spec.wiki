The brushes specification defines how brushes are associated with [matrix diagram](https://github.com/figure-io/polymer-matrix-diagram) data.


``` javascript
var spec = {
	...,
	'brushes': {
		'x': {...},
		'y': {...},
		...
	},
	...
};
```

The specification defines two brushes, `x` and `y`, which are intended as `axis` brushes, but additional brushes are permitted.

---
## x

Specification for an x-axis brush.

``` javascript
var spec = {
	...,
	'brushes': {
		'x': {
			'description': '...',
			'data': {...}
		},
		...
	}
};

var x = spec.brushes.x;
```

<a name="x-description"></a>
### x.description

[__optional__] Provides a brush description. The description must be a `string`.

``` javascript
x.description = 'Enables matrix diagram column pan and zoom.';
```


<a name="x-data"></a>
### x.data

Sub-specification for data associated with the brush. 

``` javascript
x.data = {
	'name': '...',
	'transforms': [
		{...},
		{...},
		...
	]
};
```


<a name-"x-data-name"></a>
#### x.data.name

The unique `name` of the associated data (see the [data specification](https://github.com/figure-io/matrix-diagram-spec/wiki/data)). The value must be a `string`.

``` javascript
x.data.name = '5678';
```


<a name="x-data-transforms"></a>
#### x.data.transforms

[__optional__] An `array` of transformations to apply to the data associated with the brush. Each transform should be an `object` with a `type` field, indicating the type of transform to be performed.

``` javascript
x.data.transforms = [
	{'type': 'transform1',...},
	{'type': 'transform2',...},
	...
];
```

Note: transforms are generator/data-pipeline specific. Transform parameters required in the transformation `object` will be particular to the transform and should be determined from the relevant transform documentation.



---
## y

Specification for a y-axis brush.

``` javascript
var spec = {
	...,
	'brushes': {
		...,
		'y': {
			'description': '...',
			'data': {...}
		}
	}
};

var y = spec.brushes.y;
```

<a name="y-description"></a>
### y.description

[__optional__] Provides a brush description. The description must be a `string`.

``` javascript
y.description = 'Enables matrix diagram row pan and zoom.';
```


<a name="y-data"></a>
### y.data

Sub-specification for data associated with the brush. 

``` javascript
y.data = {
	'name': '...',
	'transforms': [
		{...},
		{...},
		...
	]
};
```


<a name-"y-data-name"></a>
#### y.data.name

The unique `name` of the associated data (see the [data specification](https://github.com/figure-io/matrix-diagram-spec/wiki/data)). The value must be a `string`.

``` javascript
y.data.name = '1357';
```


<a name="y-data-transforms"></a>
#### y.data.transforms

[__optional__] An `array` of transformations to apply to the data associated with the brush. Each transform should be an `object` with a `type` field, indicating the type of transform to be performed.

``` javascript
y.data.transforms = [
	{'type': 'transform1',...},
	{'type': 'transform2',...},
	...
];
```

Note: transforms are generator/data-pipeline specific. Transform parameters required in the transformation `object` will be particular to the transform and should be determined from the relevant transform documentation.
