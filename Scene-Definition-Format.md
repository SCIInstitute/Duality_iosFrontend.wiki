# Top-level JSON objects
### `metadata` (required)
* `name` (required, string): The name of the scene which is displayed to the user in the scene selection dialog.
* `description` (required, string): A description of the content of the scene which is displayed to the user in the scene selection dialog.
* `url`(optional, string): URL of a website for the in in-app WebView.

```
"metadata":
{
    "name": "example",
    "description": "An example scene"

}
```

### `transforms` (JSON object, optional)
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
### `initialView` (JSON object, optional)
* `3d` (JSON object, optional): The initial 3d view.
** `translation` (JSON array, required): The initial camera position.
** `rotation` (transform, required): The initial camera rotation.
* `2d` (JSON object, optional): The initial 2d view.
** `translation` (JSON array, required): The initial positioning of the scene.
** `rotation` (float, required): The initial rotation angle of the scene.
** `zoom` (float, required): The initial zoom factor.
** `axis` (string, required): The initially selected view axis. Valid values are: 'x', 'y', 'z'.
** `slice` (float, reuiqred): The initially selected slice.

### `scene` (required)
Conatins an array of [scene nodes](#Scene-Node-Objects). Each scene node is either a [geometry node](#Geometry-Node) or a [volume node](#Volume-Node).

# Scene Node Objects
* `name` (required, string): The name of the node.
* `type` (required, string): Determines the type of the node; `geometry` for geometry nodes, `volume` for volume nodes.
* `view2d` (optional, bool): Determines whether the node is visible in the 2D view. Default is `true`.
* `view3d` (optional, bool): Determines whether the node is visible in the 3D view. Default is `true`.

## Geometry Node

## Volume Node