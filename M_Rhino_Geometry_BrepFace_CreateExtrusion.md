# BrepFace.CreateExtrusion Method 
 

Extrude a face in a Brep.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Brep CreateExtrusion(
	Curve pathCurve,
	bool cap
)
```

**VB**<br />
``` VB
Public Function CreateExtrusion ( 
	pathCurve As Curve,
	cap As Boolean
) As Brep
```


#### Parameters
&nbsp;<dl><dt>pathCurve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />The path to extrude along.</dd><dt>cap</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the extrusion is capped with a translation of the face being extruded</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a><br />A Brep on success or null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BrepFace">BrepFace Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />