# Top-level JSON objects
### `metadata` (required)
* `name` (required, string): The name of the scene which is displayed to the user in the scene selection dialog.
* `description` (required, string): A description of the content of the scene which is displayed to the user in the scene selection dialog.

```
"metadata":
{
    "name": "example",
    "description": "An example scene"
}
```

### `transforms` (optional)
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

### `scene` (required)
Conatins an array of scene nodes. Each scene node is either a geometry node or a volume node.