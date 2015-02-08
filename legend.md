The [legend](https://github.com/figure-io/chart-metadata-terms) specification defines legend entries associated with visual encodings.


``` javascript
var spec = {
	...,
	'legend': {
		'fill': {...},
		'fillOpacity': {...}
	},
	...
};
```

The specification includes 2 legend entries: `fill` and `fillOpacity`.


---
### fill

[__optional__] The `fill` specification defines legend entry data which describes the significance of fill color variation.

``` javascript
var spec = {
	...,
	'legend': {
		'fill': {
			'label': '...'
		},
		...
	},
	...
};

var fill = spec.legend.fill;
```


<a name="fill-label"></a>
### fill.label

Specifies the legend entry `label` required for interpreting `fill` color. The `label` value must be a `string`.

``` javascript
fill.label = 'cohorts';
```



---
### fillOpacity

[__optional__] The `fillOpacity` specification defines legend entry data which describes the significance of fill opacity variation.

``` javascript
var spec = {
	...,
	'legend': {
		...,
		'fillOpacity': {
			'label': '...'
		}
	},
	...
};

var opacity = spec.legend.fillOpacity;
```


<a name="opacity-label"></a>
### opacity.label

Specifies the legend entry `label` required for interpreting `fill opacity`. The `label` value must be a `string`.

``` javascript
opacity.label = 'correlation';
```