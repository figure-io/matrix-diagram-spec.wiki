The `meta` specification includes any information associated with a [matrix diagram](https:/github.com/figure-io/polymer-matrix-diagram) that is not essential for understanding the diagram itself. For example, a diagram `title` and `description`, while possibly useful in placing the diagram in context, are not essential for reading and understanding the diagram.

``` javascript
var spec = {
	...,
	'meta': {
		'title': '',
		'description': ''
	},
	....
};
```

### title

[__optional__] The matrix diagram `title`. The value should be a `string`. 

``` javascript
spec.meta.title = 'My Matrix Diagram';
```

Note: as the chart `title` is optional, a matrix diagram generator may choose not to support its inclusion in the generated graphic.


### description

[__optional__] A description of the diagram and its contents. A common use for the description would be as a figure caption. The value should be a `string`.

``` javascript
spec.meta.description = 'This diagram provides an alternative to force diagrams when displaying network data.';
```

Note: as the chart `description` is optional, a matrix diagram generator may choose not to support its inclusion in the generated graphic.


