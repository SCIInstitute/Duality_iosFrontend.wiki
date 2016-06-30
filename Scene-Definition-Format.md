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
* `metadata` (required)
* `transforms` (optional)
* `initialView` (optional)
* `scene` (required)

## `metadata`
* `name` (required, string): The name of the scene which is displayed to the user in the scene selection dialog. 
* `description` (required, string): A description of the content of the scene which is displayed to the user in the scene selection dialog.
* `url`(optional, string): URL of a website for the in in-app WebView.

```
"metadata":
{
    "name": "example",
    "description": "An example scene",
    "url": "http://sci.utah.edu"
}
```

## `transforms`
Contains a mapping of names to matrices. The names can be used in other places to refer to these predefined matrices.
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
* `3d` (optional): The initial 3d view.
* `2d` (optional): The initial 2d view.

### `3d`
* `translation` (required, 3d vector): The initial camera position.
* `rotation` (required, transform): The initial camera rotation.

### `2d`
* `translation` (required, 2d vector): The initial positioning of the scene.
* `rotation` (required, float): The initial rotation angle of the scene.
* `zoom` (required, float): The initial zoom factor.
* `axis` (required, string): The initially selected view axis. Valid values are: 'x', 'y', 'z'.
* `slice` (required, float): The initially selected slice.

## `scene` (required)
Conatins an array of [scene nodes](#Scene-Node-Objects). Each scene node is either a [geometry node](#Geometry-Node) or a [volume node](#Volume-Node).

### Geometry Node

### Volume Node