The following is an example [matrix diagram](https://github.com/figure-io/polymer-matrix-diagram) specification...

``` javascript
{
	"name": "Beep",
	"type": "matrix-diagram",
	"meta": {
		"title": "Woo",
		"description": "Boop da boop."
	},
	"data": [
		{
			"name": "dat1",
			"description": "Dat a dat dat dat",
			"rownames": [ "a", "b", "c" ],
			"colnames": [ "d", "e", "f" ],
			"values": [
				[
					{ "a": 1, "b": 0.5 },
					{ "a": 0, "b": 0.25 },
					{ "a": 1, "b": 1 }
				],
				[
					{ "a": 0, "b": 0.5 },
					{ "a": 1, "b": 0.25 },
					{ "a": 0, "b": 1 }
				],
				[
					{ "a": 1, "b": 0.15 },
					{ "a": 1, "b": 0.85 },
					{ "a": 0, "b": 0 }
				]
			]
		},
		{
			"name": "dat2",
			"description": "Rat a tat tat",
			"url": "http://127.0.0.1:9090/path/to/data",
			"format": {
				"type": "json",
				"fields": {
					"rownames": "cols",
					"colnames": "rows",
					"values": "vals"
				}
			}
		},
		{
			"name": "dat3",
			"description": "Tat a tat tat",
			"url": "http://somewhere.com/path/to/data",
			"format": {
				"type": "csv"
			}
		}
	],
	"canvas": {
		"width": 600,
		"height": 400,
		"padding": {
			"left": 40,
			"right": 40,
			"top": 40,
			"bottom": 40
		}
	},
	"scales": {
		"x": {
			"type": "ordinal",
			"description": "",
			"domain": [ 3, 1, 2 ],
			"range": "width"
		},
		"y": {
			"type": "ordinal",
			"description": "",
			"domain": [ 2, 1, 3 ],
			"range": "height"
		},
		"z": {
			"type": "linear",
			"description": "",
			"domain": {
				"min": 0,
				"max": 1
			},
			"range": {
				"min": 0,
				"max": 1
			}
		},
		"color": {
			"type": "ordinal",
			"description": "",
			"domain": {
				"min": 0,
				"max": 1
			},
			"range": [
				"#eee",
				"#ccc",
				"#474747"
			]
		}
	},
	"axes": {
		"x": {
			"scale": "x",
			"label": "My Columns"
		},
		"y": {
			"scale": "y",
			"label": "My Rows"
		}
	},
	"marks": [
		{
			"name": "Baz",
			"type": "rect",
			"description": "Marky mark marks",
			"data": {
				"name": "dat1"
			},
			"properties": {
				"fill": {
					"scale": "color",
					"field": "a"
				},
				"fillOpacity": {
					"scale": "z",
					"field": "b"
				}
			}
		}
	],
	"legend": {
		"fill": {
			"label": "Fizz"
		},
		"fillOpacity": {
			"label": "Buzz"
		}
	},
	"brushes": {
		"x": {
			"data": {
				"name": "dat2"
			}
		},
		"y": {
			"data": {
				"name": "dat3"
			}
		}
	},
	"settings": {
		"autoResize": true,
		"autoUpdate": true,
		"transitions": {
			"duration": 2500
		},
		"interactions": {
			"brushable": true,
			"brushableRows": false,
			"brushableCols": false,
			"sortableRows": true,
			"sortableCols": true,
			"resizable": false
		}
	}
}
```