The settings specification defines additional [matrix diagram](https://github.com/figure-io/polymer-matrix-diagram) settings specific to diagram generators. The settings documented here should not be assumed as standards. Generators may choose to not implement certain settings, especially those which are not applicable; e.g., a generator which outputs static matrix diagrams has no need for transitions or interactions. Generators which do generate interactive diagrams (e.g., browser-based) are __strongly__ encouraged to support the various sub-specifications listed below.


``` javascript
var spec = {
	...,
	'settings': {
		'autoResize': false,
		'autoUpdate': false,
		'transitions': {...},
		'interactions': {...}
	}
};

var settings = spec.settings;
```

<a name="autoresize"></a>
### settings.autoResize

[__optional__] Specifies whether a matrix diagram should automatically resize whenever the view container (e.g., browser `window`) resizes. The setting value must be a `boolean`.

``` javascript
setting.autoResize = true;
```


<a name="autoupdate"></a>
### settings.autoUpdate

[__optional__] Specifies whether a matrix diagram should whenever a diagram setting changes. The setting value must be a `boolean`.

``` javascript
setting.autoUpdate = true;
```


<a name="transitions"></a>
### settings.transitions

[__optional__] The `transitions` sub-specification defines transition settings.


``` javascript
settings.transitions = {
	'duration': 2500 // ms
};
```

<a name="transitions-duration"></a>
#### settings.transitions.duration

[__optional__] Specifies the diagram transition `duration` in milliseconds. The setting value must be `numeric`.

``` javascript
settings.transitions.duration = 1000; // 1 sec
```



<a name="interactions"></a>
### settings.interactions

[__optional__] The `interactions` sub-specification defines possible interaction settings; e.g., user initiated sorting, brushing, resizing, etc.


``` javascript
settings.interactions = {
	'brushable': false,
	'brushableRows': false,
	'brushableCols': false,
	'sortableRows': false,
	'sortableCols': false,
	'resizable': false
};
```


<a name="interactions-brushable"></a>
#### settings.interactions.brushable

[__optional__] Specifies if a diagram should be `brushable`. The setting value must be a `boolean`.

``` javascript
settings.interactions.brushable = true;
```


<a name="interactions-brushableRows"></a>
#### settings.interactions.brushableRows

[__optional__] Specifies if a diagram should have a brushable y-axis. The setting value must be a `boolean`.

``` javascript
settings.interactions.brushableRows = true;
```


<a name="interactions-brushableCols"></a>
#### settings.interactions.brushableCols

[__optional__] Specifies if a diagram should have a brushable x-axis. The setting value must be a `boolean`.

``` javascript
settings.interactions.brushableCols = true;
```


<a name="interactions-sortableRows"></a>
#### settings.interactions.sortableRows

[__optional__] Specifies if a diagram should have sortable rows. The setting value must be a `boolean`.

``` javascript
settings.interactions.sortableRows = true;
```


<a name="interactions-sortableCols"></a>
#### settings.interactions.sortableCols

[__optional__] Specifies if a diagram should have sortable columns. The setting value must be a `boolean`.

``` javascript
settings.interactions.sortableCols = true;
```


<a name="interactions-resizable"></a>
#### settings.interactions.resizable

[__optional__] Specifies if a diagram can be manually resized. The setting value must be a `boolean`.

``` javascript
settings.interactions.resizable = true;
```

