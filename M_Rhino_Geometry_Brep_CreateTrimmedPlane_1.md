# Brep.CreateTrimmedPlane Method (Plane, IEnumerable(Curve))
 

Create a Brep trimmed plane.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Brep CreateTrimmedPlane(
	Plane plane,
	IEnumerable<Curve> curves
)
```

**VB**<br />
``` VB
Public Shared Function CreateTrimmedPlane ( 
	plane As Plane,
	curves As IEnumerable(Of Curve)
) As Brep
```


#### Parameters
&nbsp;<dl><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />Plane that will be trimmed.</dd><dt>curves</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Curve">Curve</a>)<br />A list of curves that form a simple (no self intersections) closed curve that defines the outer boundary of the trimmed plane.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a><br />Resulting brep or null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="Overload_Rhino_Geometry_Brep_CreateTrimmedPlane">CreateTrimmedPlane Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />