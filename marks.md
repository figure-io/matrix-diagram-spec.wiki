The [marks](https://github.com/figure-io/chart-metadata-terms) specification lists the visual encodings and their association to [matrix diagram](https://github.com/figure-io/polymer-matrix-diagram) data. The value must be an `array`.

``` javascript
var spec = {
	...,
	'marks': [
		{...},
		{...},
		...
	],
	...
};
```

The specification may include multiple marks, each of a different type; however, [matrix diagram](https://github.com/figure-io/polymer-matrix-diagram) generators should only be required to support a single a mark type: `rect`.


---
## rect

The `rect` mark specification defines the principle mark type for [matrix diagrams](https://github.com/figure-io/polymer-matrix-diagram).

``` javascript
var spec = {
	...,
	'marks': [
		{
			'name': '...',
			'type': 'rect',
			'description': '...',
			'data': {...},
			'properties': {...}
		}
	],
	...
};

var mark = spec.marks[ 0 ];
```

<a name="rect-name"></a>
### mark.name

A unique `name` for the mark. The `name` must be a `string` and serves as a reference to be used by other specification elements.

``` javascript
mark.name = 'correlation values';
```

<a name="rect-type"></a>
### mark.type

Specifies the mark `type`. To specify a `rect` mark, the only permitted value is `rect`.

``` javascript
mark.type = 'rect';
```


<a name="rect-desc"></a>
### mark.description

[__optional__] A description of the mark. The `description` must be a `string`.

``` javascript
mark.description = 'Each rect is the correlation between X and Y.';
```


<a name="rect-data"></a>
### mark.data

Sub-specification which specifies the data associated with the mark.

``` javascript
mark.data = {
	'name': '...',
	'transforms': [
		{...},
		{...},
		...
	]
};
```


<a name-"rect-data-name"></a>
#### mark.data.name

The unique `name` of the associated data (see the [data specification](https://github.com/figure-io/matrix-diagram-spec/wiki/data)). The value must be a `string`.

``` javascript
mark.data.name = '1234';
```


<a name="rect-data-transforms"></a>
#### mark.data.transforms

[__optional__] An `array` of transformations to apply to the data associated with the mark. Each transform should be an `object` with a `type` field, indicating the type of transform to be performed.

``` javascript
mark.data.transforms = [
	{'type': 'transform1',...},
	{'type': 'transform2',...},
	...
];
```

Note: transforms are generator/data-pipeline specific. Transform parameters required in the transformation `object` will be particular to the transform and should be determined from the relevant transform documentation.



<a name="rect-props"></a>
### mark.properties

Sub-specification for individual rectangle properties.

``` javascript
mark.properties = {
	'fill': {...},
	'fillOpacity': {...}
};
```

<a name="rect-props-fill"></a>
#### mark.properties.fill

Specifies the mark fill color.

``` javascript
mark.properties.fill = {
	'scale': 'color',
	'field': null
};
```

<a name="rect-props-fill-scale"></a>
##### mark.properties.fill.scale

Specifies the scale associated with the fill color. The only permitted value is `color`.

``` javascript
mark.properties.fill.scale = 'color';
```

<a name="rect-props-fill-field"></a>
##### mark.properties.fill.field

Specifies the value field which maps to fill color. The field value essentially defines the data accessor. The value must be either a `string`, `number` (i.e., `array` index), or `null`. If `null`, the diagram generator should set the fill color to a constant value.

``` javascript
mark.properties.fill.field = 'a';
```

This would correspond to a value accessor

``` javascript
function fill( d, i ) {
	return d.a;
};
```



<a name="rect-props-fillopacity"></a>
#### mark.properties.fillOpacity

Specifies the mark fill opacity.

``` javascript
mark.properties.fillOpacity = {
	'scale': 'z',
	'field': null
};
```

<a name="rect-props-fillopacity-scale"></a>
##### mark.properties.fillOpacity.scale

Specifies the scale associated with the fill opacity. The only permitted value is `z`.

``` javascript
mark.properties.fillOpacity.scale = 'z';
```

<a name="rect-props-fillopacity-field"></a>
##### mark.properties.fillOpacity.field

Specifies the value field which maps to fill opacity. The field value essentially defines the data accessor. The value must be either a `string`, `number` (i.e., `array` index), or `null`. If `null`, the diagram generator should set the fill opacity to a constant value: `1`.

``` javascript
mark.properties.fillOpacity.field = 1;
```

This would correspond to a value accessor

``` javascript
function fillOpacity( d, i ) {
	return d[ 1 ];
};
```
