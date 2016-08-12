# MeshingParameters.DocumentCurrentSetting Method 
 

Gets the MeshingParameters that are currently set for a document. These are the same settings that are shown in the DocumentProperties "mesh settings" user interface.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static MeshingParameters DocumentCurrentSetting(
	RhinoDoc doc
)
```

**VB**<br />
``` VB
Public Shared Function DocumentCurrentSetting ( 
	doc As RhinoDoc
) As MeshingParameters
```


#### Parameters
&nbsp;<dl><dt>doc</dt><dd>Type: <a href="T_Rhino_RhinoDoc">Rhino.RhinoDoc</a><br />A Rhino document to query.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_MeshingParameters">MeshingParameters</a><br />Meshing parameters of the document.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>If doc is null.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_MeshingParameters">MeshingParameters Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />