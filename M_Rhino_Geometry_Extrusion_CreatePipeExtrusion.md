# Extrusion.CreatePipeExtrusion Method 
 

Gets an extrusion form of a pipe.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Extrusion CreatePipeExtrusion(
	Cylinder cylinder,
	double otherRadius,
	bool capTop,
	bool capBottom
)
```

**VB**<br />
``` VB
Public Shared Function CreatePipeExtrusion ( 
	cylinder As Cylinder,
	otherRadius As Double,
	capTop As Boolean,
	capBottom As Boolean
) As Extrusion
```


#### Parameters
&nbsp;<dl><dt>cylinder</dt><dd>Type: <a href="T_Rhino_Geometry_Cylinder">Rhino.Geometry.Cylinder</a><br />IsFinite must be true.</dd><dt>otherRadius</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />If cylinder.Radius is less than other radius, then the cylinder will be the inside of the pipe.</dd><dt>capTop</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the end at cylinder.Height2 will be capped.</dd><dt>capBottom</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the end at cylinder.Height1 will be capped.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Extrusion">Extrusion</a><br />Extrusion on success. null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Extrusion">Extrusion Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />