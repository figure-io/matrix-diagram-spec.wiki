## Matrix Diagram Specification

This wiki documents a specification for [matrix diagrams](https://github.com/figure-io/polymer-matrix-diagram). The specification is comprised of several sub-specifications, which are documented here and in respective wiki pages.

The specification has two intentions:

1. 	as a documentation format for matrix diagrams
2. 	as a standard matrix diagram generators should implement

The advantage of such a specification is portability from one matrix diagram implementation to another. While design details may differ, e.g., default colors, mark sizes, etc, the basic essence of a matrix diagram (i.e., data representation fidelity) should be consistent across implementations. Thus, the broader aim of this specification is to provide an interchange format capable of facilitating cross-implementation interoperability.

What follows is the specification broken down into its sub-specifications. Unless otherwise noted, all fields are __mandatory__.


## Specification

The sub-specifications are as follows...

``` javascript
var spec = {
	'name': '...',
	'type': '...',
	'meta': {...},
	'data': [...],
	'canvas': {...},
	'scales': {...},
	'axes': {...},
	'marks': [...],
	'legend': {...},
	'brushes': {...},
	'transitions': {...},
	'interactions': {...},
	'settings': {...}
};
```


<a name="name"></a>
### spec.name

A unique chart specification `name`. The value should be a `string` and should serve as a unique identifier for the specification.

``` javascript
spec.name = 'matrix-diagram-1234';
```

TODO: consider replacing this with `id`.


<a name="type"></a>
### spec.type

The chart specification `type`. The only accepted value for a matrix diagram specification is `matrix-diagram`. Providing this field unambiguously indicates that the specification applies to matrix diagrams.

``` javascript
spec.type = 'matrix-diagram';
```


<a name="meta"></a>
### [spec.meta](https://github.com/figure-io/matrix-diagram-spec/wiki/meta)

The `meta` specification includes any information associated with a matrix diagram that is not essential for understanding the diagram itself. For example, a diagram `title` and `description`, while possibly useful in placing the diagram in context, are not essential for reading and understanding the diagram.

``` javascript
spec.meta = {...};
```

Consult the wiki [page](https://github.com/figure-io/matrix-diagram-spec/wiki/meta) for the complete meta specification.


<a name="data"></a>
### [spec.data](https://github.com/figure-io/matrix-diagram-spec/wiki/data)

The `data` specification includes the data sources from which to generate the matrix diagram. The value must be an `array`.

The specification may include multiple data sources, each of a different type.

``` javascript
spec.data = [...];
```

Consult the wiki [page](https://github.com/figure-io/matrix-diagram-spec/wiki/data) for the complete data specification.



<a name="canvas"></a>
### [spec.canvas](https://github.com/figure-io/matrix-diagram-spec/wiki/canvas)

The [`canvas`](https://github.com/figure-io/chart-metadata-terms) (i.e., the available area in which to draw chart elements and encode data values) specification stipulates the matrix diagram layout.

``` javascript
spec.canvas = {...};
```

Consult the wiki [page](https://github.com/figure-io/matrix-diagram-spec/wiki/canvas) for the complete canvas specification.



<a name="scales"></a>
### [spec.scales](https://github.com/figure-io/matrix-diagram-spec/wiki/scales)

The scales specification defines how data should be mapped to visual encodings; e.g., pixel locations, fill colors, and fill opacities.


``` javascript
spec.scales = {...};
```

Consult the wiki [page](https://github.com/figure-io/matrix-diagram-spec/wiki/scales) for the complete scales specification.



<a name="axes"></a>
### [spec.axes](https://github.com/figure-io/matrix-diagram-spec/wiki/axes)

The [axes](https://github.com/figure-io/chart-metadata-terms) specification defines the matrix diagram axes.

``` javascript
spec.axes = {...};
```

Consult the wiki [page](https://github.com/figure-io/matrix-diagram-spec/wiki/axes) for the complete axes specification.



<a name="marks"></a>
### [spec.marks](https://github.com/figure-io/matrix-diagram-spec/wiki/marks)

The [marks](https://github.com/figure-io/chart-metadata-terms) specification lists the visual encodings and their association to diagram data.

``` javascript
spec.marks = [...];
```

Consult the wiki [page](https://github.com/figure-io/matrix-diagram-spec/wiki/marks) for the complete marks specification.



<a name="legend"></a>
### [spec.legend](https://github.com/figure-io/matrix-diagram-spec/wiki/legend)

The [legend](https://github.com/figure-io/chart-metadata-terms) specification defines legend entries associated with visual encodings.


``` javascript
spec.legend = {...};
```

Consult the wiki [page](https://github.com/figure-io/matrix-diagram-spec/wiki/legend) for the complete legend specification.



<a name="brushes"></a>
### [spec.brushes](https://github.com/figure-io/matrix-diagram-spec/wiki/brushes)

The brushes specification defines how axis brushes are associated with diagram data.


``` javascript
spec.brushes = {...};
```

Consult the wiki [page](https://github.com/figure-io/matrix-diagram-spec/wiki/brushes) for the complete brushes specification.



<a name="transitions"></a>
### [spec.transitions](https://github.com/figure-io/matrix-diagram-spec/wiki/transitions)

The transitions specification defines transition settings.


``` javascript
spec.transitions = {...};
```

Consult the wiki [page](https://github.com/figure-io/matrix-diagram-spec/wiki/transitions) for the complete transitions specification.




<a name="interactions"></a>
### [spec.interactions](https://github.com/figure-io/matrix-diagram-spec/wiki/interactions)

The interactions specification defines possible interaction settings; e.g., user initiated sorting, brushing, resizing, etc.


``` javascript
spec.interactions = {...};
```

Consult the wiki [page](https://github.com/figure-io/matrix-diagram-spec/wiki/interactions) for the complete interactions specification.



<a name="settings"></a>
### [spec.settings](https://github.com/figure-io/matrix-diagram-spec/wiki/settings)

The settings specification defines additional matrix diagram settings tailored to diagram generators.


``` javascript
spec.settings = {...};
```

Consult the wiki [page](https://github.com/figure-io/matrix-diagram-spec/wiki/settings) for the complete settings specification.