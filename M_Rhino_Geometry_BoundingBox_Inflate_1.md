# BoundingBox.Inflate Method (Double, Double, Double)
 

Inflate the box with custom amounts in all directions. Inflating with negative amounts may result in decreasing boxes. 
InValid boxes can not be inflated.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void Inflate(
	double xAmount,
	double yAmount,
	double zAmount
)
```

**VB**<br />
``` VB
Public Sub Inflate ( 
	xAmount As Double,
	yAmount As Double,
	zAmount As Double
)
```


#### Parameters
&nbsp;<dl><dt>xAmount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Amount (in model units) to inflate this box in the x direction.</dd><dt>yAmount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Amount (in model units) to inflate this box in the y direction.</dd><dt>zAmount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Amount (in model units) to inflate this box in the z direction.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BoundingBox">BoundingBox Structure</a><br /><a href="Overload_Rhino_Geometry_BoundingBox_Inflate">Inflate Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />