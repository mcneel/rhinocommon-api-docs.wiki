# SubD.ChamferVertex Method 
 

Removes a vertex and inserts a face using some parameters.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void ChamferVertex(
	int vertexIndex,
	DistancingMode mode,
	double distance
)
```

**VB**<br />
``` VB
Public Sub ChamferVertex ( 
	vertexIndex As Integer,
	mode As DistancingMode,
	distance As Double
)
```


#### Parameters
&nbsp;<dl><dt>vertexIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index of the vertex where insertion should happen.</dd><dt>mode</dt><dd>Type: <a href="T_Rhino_Geometry_DistancingMode">Rhino.Geometry.DistancingMode</a><br />The distance mode.</dd><dt>distance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The distance, in terms defined with mode: units or unary values, where 0 is start and 1 is end.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_SubD">SubD Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />