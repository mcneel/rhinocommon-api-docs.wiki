# ViewportInfo.GetXform Method 
 

Computes a transform from a coordinate system to another.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Transform GetXform(
	CoordinateSystem sourceSystem,
	CoordinateSystem destinationSystem
)
```

**VB**<br />
``` VB
Public Function GetXform ( 
	sourceSystem As CoordinateSystem,
	destinationSystem As CoordinateSystem
) As Transform
```


#### Parameters
&nbsp;<dl><dt>sourceSystem</dt><dd>Type: <a href="T_Rhino_DocObjects_CoordinateSystem">Rhino.DocObjects.CoordinateSystem</a><br />The coordinate system to map from.</dd><dt>destinationSystem</dt><dd>Type: <a href="T_Rhino_DocObjects_CoordinateSystem">Rhino.DocObjects.CoordinateSystem</a><br />The coordinate system to map into.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Transform">Transform</a><br />The 4x4 transformation matrix (acts on the left).

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ViewportInfo">ViewportInfo Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />