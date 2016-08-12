# Brep.Split Method (Brep, Double)
 

Splits a Brep into pieces.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Brep[] Split(
	Brep splitter,
	double intersectionTolerance
)
```

**VB**<br />
``` VB
Public Function Split ( 
	splitter As Brep,
	intersectionTolerance As Double
) As Brep()
```


#### Parameters
&nbsp;<dl><dt>splitter</dt><dd>Type: <a href="T_Rhino_Geometry_Brep">Rhino.Geometry.Brep</a><br />A splitting surface or polysurface.</dd><dt>intersectionTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The tolerance with which to compute intersections.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a>[]<br />A new array of breps. This array can be empty.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="Overload_Rhino_Geometry_Brep_Split">Split Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />