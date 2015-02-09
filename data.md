The `data` specification includes the data sources from which to generate the [matrix diagram](https://github.com/figure-io/polymer-matrix-diagram). The value must be an `array`.

``` javascript
var spec = {
	...,
	'data': [
		{...},
		{...},
		...
	],
	...
};
```

The specification may include multiple data sources, each of a different type. The following data source types are permitted...

---
## inline

An inline data source embeds diagram data directly in the matrix diagram specification.

``` javascript
var spec = {
	...,
	'data': [
		{
			'name': '...',
			'description': '...',
			'rownames': [],
			'colnames': [],
			'values': [[],...],
			'transforms': [{...}]
		},
		...
	],
	...
};

var d = spec.data[ i ];
```

<a name="inline-name"></a>
### d.name

A unique `name` for the data. The `name` must be a `string` and serves as a reference for other specification elements.

``` javascript
d.name = '1234';
```

<a name="inline-desc"></a>
### d.description

[__optional__] A description of the data. The `description` must be a `string`.

``` javascript
d.description = 'Data collected on 02-06-2014 20:31:53. Cross-correlation matrix between individuals in cohort X and individuals in cohort Y.';
```

<a name="inline-rownames"></a>
### d.rownames

An `array` of row names. If set to an empty `array`, diagram generators should assign the row index as the row name.

``` javascript
d.rownames = [ 'f', 'g', 'h' ];
```


<a name="inline-colnames"></a>
### d.colnames

An `array` of column names. If set to an empty `array`, diagram generators should assign the column index as the column name.

``` javascript
d.colnames = [ 'foo', 'bar', 'baz', 'buzz' ];
```


<a name="inline-values"></a>
### d.values

An `array` of `arrays`, where each nested `array` corresponds to a row. Each element within a row corresponds to a column.

``` javascript
d.values = [
	[
		{'a': 1, 'b': 0.5},
		{'a': 0, 'b': 0.25},
		{'a': 1, 'b': 0.17},
		{'a': 1, 'b': 0.52}
	],
	[
		{'a': 1, 'b': 0.2},
		{'a': 1, 'b': 0.63},
		{'a': 1, 'b': 0.80},
		{'a': 0, 'b': 0.4}
	],
	[
		{'a': 0, 'b': 0.21},
		{'a': 0, 'b': 0.3},
		{'a': 1, 'b': 0.99},
		{'a': 0, 'b': 1}
	]
];
```

<a name="inline-transforms"></a>
### d.transforms

[__optional__] An `array` of transformations to apply to the data. Each transform should be an `object` with a `type` field, indicating the type of transform to be performed.

``` javascript
d.transforms = [
	{'type': 'transform1',...},
	{'type': 'transform2',...},
	...
];
```

Note: transforms are generator/data-pipeline specific. Transform parameters required in the transformation `object` will be particular to the transform and should be determined from the relevant transform documentation.



---
## URL

A url data source specifies how to access a remote dataset for inclusion in the [matrix diagram](https://github.com/figure-io/polymer-matrix-diagram).

``` javascript
var spec = {
	...,
	'data': [
		...,
		{
			'name': '...',
			'description': '...',
			'url': '...',
			'format': {...},
			'transforms': [{...}]
		},
		...
	],
	...
};

var d = spec.data[ j ];
```

<a name="url-name"></a>
### d.name

A unique `name` for the data. The `name` must be a `string` and will be referenced by other specification elements.

``` javascript
d.name = '5678';
```

<a name="url-desc"></a>
### d.description

[__optional__] A description of the data. The `description` must be a `string`.

``` javascript
d.description = 'Data accessed via the XYZ api.';
```


<a name="url-url"></a>
### d.url

The `url` from which to access the diagram data. The `url` must be a valid URI.

``` javascript
d.url = '127.0.0.0.1:8080/path/to/data';
```


<a name="url-format"></a>
### d.format

The format specification provides information to parsers as to how a parser should handle accessed data. 

``` javascript
d.format = {
	'type': '',
	'fields': {
		'rownames': '...',
		'colnames': '...',
		'values': '...'
	}
};
```

#### d.format.type

The format specification must include a `type` field having possible values: `json`, `csv`, or `tsv`.

``` javascript
d.format.type = 'csv';
```


#### d.format.fields

[__optional__] For `json` data, the `fields` property allows JSON paths to be mapped to the canonical data fields (i.e., `rownames`, `colnames`, and `values`). If a canonical field is not provided, a parser should assume that the JSON path directly maps to the canonical field. For example,

``` javascript
d.format.fields = {
	'rownames': 'rows',
	'colnames': 'cols',
	'values': 'vals'
};
```

maps the following JSON data to canonical fields.

``` javascript
var dat = {
	'rows': ['f', 'g', 'h' ],
	'cols': ['foo', 'bar', 'buzz', 'bap'],
	'vals': [
		[...],
		[...],
		...
	]
};
```

<a name="url-transforms"></a>
### d.transforms

[__optional__] An `array` of transformations to apply to the data. Each transform should be an `object` with a `type` field, indicating the type of transform to be performed.

``` javascript
d.transforms = [
	{'type': 'transform1',...},
	{'type': 'transform2',...},
	...
];
```

Note: transforms are generator/data-pipeline specific. Transform parameters required in the transformation `object` will be particular to the transform and should be determined from the relevant transform documentation.



---
## source

A source data item references another named data item in the diagram specification.

``` javascript
var spec = {
	...,
	'data': [
		...,
		{
			'name': '...',
			'description': '...',
			'source': '...',
			'transforms': [{...}]
		}
	],
	...
};

var d = spec.data[ k ];
```

<a name="source-name"></a>
### d.name

A unique `name` for the data. The `name` must be a `string` and will be referenced by other specification elements.

``` javascript
d.name = 'beepboop';
```

<a name="source-desc"></a>
### d.description

[__optional__] A description of the data. The `description` must be a `string`.

``` javascript
d.description = 'An included dataset but with additional transformations.';
```


<a name="source-source"></a>
### d.source

The unique `name` of the referenced data source. For example, to reference the inline data example above

``` javascript
d.source = '1234';
```

<a name="source-transforms"></a>
### d.transforms

[__optional__] An `array` of transformations to apply to the data. Each transform should be an `object` with a `type` field, indicating the type of transform to be performed.

``` javascript
d.transforms = [
	{'type': 'transform1',...},
	{'type': 'transform2',...},
	...
];
```

Note: transforms are generator/data-pipeline specific. Transform parameters required in the transformation `object` will be particular to the transform and should be determined from the relevant transform documentation.
