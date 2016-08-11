# Interop.FromOnBrep Method 
 

Copies a Rhino_DotNet brep to a RhinoCommon brep class.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Brep FromOnBrep(
	Object source
)
```

**VB**<br />
``` VB
Public Shared Function FromOnBrep ( 
	source As Object
) As Brep
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />RMA.OpenNURBS.IOnBrep or RMA.OpenNURBS.OnBrep.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a><br />RhinoCommon object on success. This will be an independent copy.

## See Also


#### Reference
<a href="T_Rhino_Runtime_Interop">Interop Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />