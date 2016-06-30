# Scene Definitions
A scene definition is a folder that contains all the necessary data to display a scene. The folder must contain a JSON file named `scene.json` which defines, among other things, the (static and dynamic) objects that make up the scene. If there are static objects in the scene, the folder must contain a subfolder named `download` which contains the static data files. If there are dynamic objects in the scene, the folder must contain a subfolder named `python` which contains the Python scripts for generating the dynamic objects. **Note**: Currently the name of the scene definition folder must eqaul the name of the scene as defined in the metadata-section of the JSON file (this might be changed in the future).

Example layout of a scene definition:
```
ExampleScene
    scene.json
    download
        geoObject.g3d
        volObject.i3m
    python
        genScript1.py
        genScript2.py
```  
# JSON Format
A scene consists of the following top-level JSON objects:
* [`metadata`](#metadata) (required)
* [`transforms`](#transforms) (optional)
* [`initialView`](#initialview) (optional)
* [`scene`](#scene) (required)

## `metadata`
* `name` (required, string): The name of the scene which is displayed to the user in the scene selection dialog. 
* `description` (required, string): A description of the content of the scene which is displayed to the user in the scene selection dialog.
* `url`(optional, string): URL of a website for the in in-app WebView.

Example:
```
"metadata":
{
    "name": "example",
    "description": "An example scene",
    "url": "http://sci.utah.edu"
}
```

## `transforms`
Contains a mapping of names to [matrices](#matrix). The names can be used in other places to refer to these predefined matrices.

Example:
```
"transforms":
{
	"identity":
		[1, 0, 0, 0,
		 0, 1, 0, 0,
		 0, 0, 1, 0,
		 0, 0, 0, 1],
	"scale":
		[10, 0, 0, 0,
		 0, 10, 0, 0,
		 0, 0, 10, 0,
		 0, 0, 0, 1]
}
```
## `initialView`
* [`3d`](#3d) (optional): The initial 3d view.
* [`2d`](#2d) (optional): The initial 2d view.

### `3d`
* `translation` (required, [3d vector](#vector)): The initial camera position.
* `rotation` (required, [transform](#transform)): The initial camera rotation.

### `2d`
* `translation` (required, [2d vector](#Vector)): The initial positioning of the scene.
* `rotation` (required, float): The initial rotation angle of the scene.
* `zoom` (required, float): The initial zoom factor.
* `axis` (required, string): The initially selected view axis. Valid values are: `x`, `y`, `z`.
* `slice` (required, float): The initially selected slice.

Example:
```
"initialView":
{
	"3d":
	{
		"translation": [ 0.0, 0.0, -3.0 ],
		"rotation": "identity"
	},
	"2d":
	{
		"translation": [ 0.0, 0.0 ],
		"rotation": 90.0,
		"zoom": 0.5,
		"axis": "y",
		"slice": 0.2
	}
}
```

## `scene`
An array of scene objects, where a scene objects is either a [geometry object](#geometry-object) or a [volume object](#volume-object).

### Geometry Object
* `name` (required, string): The name of the object.
* `type` (required, string): Must be `geometry`.
* [`dataset`](#geometry-dataset) (required): A geometry dataset.

#### Geometry Dataset
* `source` (required): A data source.
* `transforms` (optional): An array of [transforms](#transform) which a are initially applied to the object.

Example geometry object:
```
{
	"name": "geometry example",
	"type": "geometry",
	"dataset":
	{
		"source":
		{
			"type": "download",
			"filename": "Pallidus.g3d"
		},
		"transforms":
		[
        	[1, 0, 0, 0,
	         0, 1, 0, 0,
		     0, 0, 1, 0,
		     0, 0, 0, 1],
		     "scale"
		]
	}
}
```

### Volume Object
* `name` (required, string): The name of the object.
* `type` (required, string): Must be `volume`.
* [`dataset`](#volume-dataset) (required): A volume dataset.
* [`tf`](#transfer-function) (optional): A transfer function. If no transfer function is specified, a default transfer function is used.

#### Volume Dataset
* [`source`](#data-source) (required): A data source.

#### Transfer Function
* [`source`](#data-source) (required): A data source.

Example Volume Object:
```
{
	"name": "volume example",
	"type": "volume",
	"dataset":
	{
		"source":
		{
			"type": "download",
			"filename": "vol.i3m"
		}
	},
	"tf":
	{
		"source":
		{
			"type": "download",
			"filename": "vol.i3m.1dt"
		}
	}
}

```

## Common JSON Objects
### Vector
A n-dimensional vector is defined by an n-element JSON array of floats.

## Matrix
A n X n-matrix is defined by a n X n-element JSON array of floats.

## Transform
A transform is _either_ a matrix _or_ a string that was predefined to refer to a [matrix](#matrix) in the [transforms section](#transforms).

## Data Source
Either a [static data source](#static-data-source) or a [dynamic data source](#dynamic-data-source).

### Static Data Source
* `type` (required, string): Must be `download`.
* `filename` (required, string): The name of file in the `download` folder of the scene definition.

Static data source example:
```
{
	"type": "download",
	"filename": "geo.g3d"
}
```

### Dynamic Data Source
* `type` (required, string): Must be `python`.
* `filename` (required, string): The filename of the Python script in the `python` folder of the scene definition.
* [`variables`](#input-variable-definition) (required): An array of input variable definitions.

#### Input Variable Definition
Either a [float input variable definition](#float-input-variable-definition) or an [enum input variable definition](#enum-input-variable-definition).

##### Float Input Variable Definition
* `type` (required, string): Must be `float`.
* `name` (required, string): The name of the variable. The Python script refers to the variable by this name.
* `label` (optional, string): A more descriptive name for the variable which is displayed in the front end. If no label is specified, the `name` will be displayed.
* `lowerBound` (required, float): The lower bound of the range of the variable.
* `upperBound` (required, float): The upper bound of the range of the variable.
* `stepSize` (required, float): The amount of increase / decrease when the value is changed in the front end.
* `defaultValue` (required, float): The initial value of the variable.

##### Enum Input Variable Definition
* `type` (required, string): Must be `float`.
* `name` (required, string): The name of the variable. The Python script refers to the variable by this name.
* `label` (optional, string): A more descriptive name for the variable which is displayed in the front end. If no label is specified, the `name` will be displayed.
* `values` (required, array of strings): The set of values that the variable may take.
* `defaultValue` (required, string): The initial value of the variable.

Dynamic data source example:
```
{
	"type": "python",
	"filename": "gen.py",
	"variables":
	[
		{
			"type": "float",
			"name": "floatVar",
			"label": "float variable example",
			"lowerBound": 1,
			"upperBound": 10,
			"stepSize": 1,
			"defaultValue": 1
		},
		{
			"type": "enum",
			"name": "enumVar",
			"label": "enum variable example",
			"values": [ "red", "green", "blue" ],
			"defaultValue": "green"
		}
	]
}
```