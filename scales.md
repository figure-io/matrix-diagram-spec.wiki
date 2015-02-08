The scales specification defines how data should be mapped to visual encodings; e.g., pixel locations, fill colors, and fill opacities.

``` javascript
var spec = {
	...,
	'scales': {
		'x': {...},
		'y': {...},
		'z': {...},
		'color': {...}
	},
	...
};
```

The specification includes 4 different scales: `x`, `y`, `z`, and `color`.

---
## x

The x-scale defines how columns should be mapped to pixel values. 

``` javascript
var spec = {
	...,
	'scales': 
		'x': {
			'type': 'ordinal',
			'description': '...',
			'domain': [...],
			'range': 'width'
		},
		...
	},
	...
};

var x = spec.scales.x;
```

<a name="x-type"></a>
### x.type

Specifies the scale `type`. The only permitted value is `ordinal`.

``` javascript
x.type = 'ordinal';
```


<a name="x-description"></a>
### x.description

[__optional__] Provides a scale description. The description must be a `string`.

``` javascript
x.description = 'Maps categories to pixels';
```


<a name="x-domain"></a>
### x.domain

Specifies the scale `domain`. The `domain` should be a list of column indices defining the column order. If set to an empty `array`, the diagram generator should use a unique ordered `array` of column indices as the scale domain.

``` javascript
x.domain = [ 3, 5, 1, 2, 4 ];
```


<a name="x-range"></a>
### x.range

Specifies the pixel range over which columns should be mapped. The only permitted value is `width`.

``` javascript
x.range = 'width';
```



---
## y

The y-scale defines how rows should be mapped to pixel values. 

``` javascript
var spec = {
	...,
	'scales': 
		'y': {
			'type': 'ordinal',
			'description': '...',
			'domain': [...],
			'range': 'height'
		},
		...
	},
	...
};

var y = spec.scales.y;
```

<a name="y-type"></a>
### y.type

Specifies the scale `type`. The only permitted value is `ordinal`.

``` javascript
y.type = 'ordinal';
```


<a name="y-description"></a>
### y.description

[__optional__] Provides a scale description. The description must be a `string`.

``` javascript
y.description = 'Maps rows to pixels';
```


<a name="y-domain"></a>
### y.domain

Specifies the scale `domain`. The `domain` should be a list of row indices defining the row order. If set to an empty `array`, the diagram generator should use a unique ordered `array` of row indices as the scale domain.

``` javascript
y.domain = [ 1, 2, 5, 3, 4, 6, 7 ];
```


<a name="y-range"></a>
### y.range

Specifies the pixel range over which rows should be mapped. The only permitted value is `height`.

``` javascript
y.range = 'height';
```



---
## z

The z-scale defines how data values should be mapped to fill opacities. 

``` javascript
var spec = {
	...,
	'scales': 
		'z': {
			'type': 'linear',
			'description': '...',
			'domain': {
				'min': null,
				'max': null
			},
			'range': {
				'min': 0,
				'max': 1
			}
		},
		...
	},
	...
};

var z = spec.scales.z;
```

<a name="z-type"></a>
### z.type

Specifies the scale `type`. The only permitted value is `linear`.

``` javascript
z.type = 'linear';
```


<a name="z-description"></a>
### z.description

[__optional__] Provides a scale description. The description must be a `string`.

``` javascript
z.description = 'Maps correlation to a fill opacity.';
```


<a name="z-domain"></a>
### z.domain

Specifies the scale `domain`. The `domain` has two fields: `min` and `max`.

``` javascript
z.domain = {
	'min': null,
	'max': null
};
```


<a name="z-domain-min"></a>
#### z.domain.min

Specifies the minimum z-value limit. If set to `null`, the limit is computed from the data values.

``` javascript
z.domain.min = -1;
```


<a name="z-domain-max"></a>
#### z.domain.max

Specifies the maximum z-value limit. If set to `null`, the limit is computed from the data values.

``` javascript
z.domain.max = 1;
```


<a name="z-range"></a>
### z.range

Specifies the range of allowed fill opacity values. The `range` has two fields: `min` and `max`.

``` javascript
z.range = {
	'min': 0,
	'max': 1
};
```


<a name="z-range-min"></a>
#### z.range.min

Specifies the minimum possible fill opacity.

``` javascript
z.range.min = 0.25;
```

The minimum value must be between `0` and `1`.


<a name="z-range-max"></a>
#### z.range.max

Specifies the maximum possible fill opacity.

``` javascript
z.range.max = 0.75;
```

The maximum value must be between `0` and `1`.





---
## color

The color-scale defines how data values should be mapped to fill colors. 

``` javascript
var spec = {
	...,
	'scales': 
		'color': {
			'type': 'ordinal',
			'description': '...',
			'domain': {
				'min': null,
				'max': null
			},
			'range': []
		}
	},
	...
};

var color = spec.scales.color;
```

<a name="color-type"></a>
### color.type

Specifies the scale `type`. The only permitted value is `ordinal`.

``` javascript
color.type = 'ordinal';
```


<a name="color-description"></a>
### color.description

[__optional__] Provides a scale description. The description must be a `string`.

``` javascript
color.description = 'Maps data values to fill colors.';
```


<a name="color-domain"></a>
### color.domain

Specifies the scale `domain`. The `domain` has two fields: `min` and `max`.

``` javascript
color.domain = {
	'min': null,
	'max': null
};
```


<a name="color-domain-min"></a>
#### color.domain.min

Specifies the minimum color-value limit. If set to `null`, the limit is computed from the data values.

``` javascript
color.domain.min = 0;
```


<a name="color-domain-max"></a>
#### color.domain.max

Specifies the maximum color-value limit. If set to `null`, the limit is computed from the data values.

``` javascript
color.domain.max = 1;
```


<a name="color-range"></a>
### color.range

Specifies an `array` of possible colors to which data values can be mapped..

``` javascript
color.range = [
	'red',
	'white',
	'blue'
];
```