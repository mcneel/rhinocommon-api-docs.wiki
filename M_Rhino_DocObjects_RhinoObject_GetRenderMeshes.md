# RhinoObject.GetRenderMeshes Method 
 

Gets the render meshes of some objects.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static ObjRef[] GetRenderMeshes(
	IEnumerable<RhinoObject> rhinoObjects,
	bool okToCreate,
	bool returnAllObjects
)
```

**VB**<br />
``` VB
Public Shared Function GetRenderMeshes ( 
	rhinoObjects As IEnumerable(Of RhinoObject),
	okToCreate As Boolean,
	returnAllObjects As Boolean
) As ObjRef()
```


#### Parameters
&nbsp;<dl><dt>rhinoObjects</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>)<br />An array, a list, or any enumerable set of Rhino objects.</dd><dt>okToCreate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the method is allowed to instantiate new meshes if they do not exist.</dd><dt>returnAllObjects</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if all objects should be returned.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_ObjRef">ObjRef</a>[]<br />An array of object references.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_RhinoObject">RhinoObject Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />