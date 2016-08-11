# Interop.FromOnMesh Method 
 

Copies a Rhino_DotNet mesh to a RhinoCommon mesh class.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Mesh FromOnMesh(
	Object source
)
```

**VB**<br />
``` VB
Public Shared Function FromOnMesh ( 
	source As Object
) As Mesh
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />RMA.OpenNURBS.IOnMesh or RMA.OpenNURBS.OnMesh.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Mesh">Mesh</a><br />RhinoCommon object on success. This will be an independent copy.

## See Also


#### Reference
<a href="T_Rhino_Runtime_Interop">Interop Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />