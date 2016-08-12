# Brep.CreateBooleanIntersection Method (Brep, Brep, Double, Boolean)
 

Compute the Solid Intersection of two Breps.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Brep[] CreateBooleanIntersection(
	Brep firstBrep,
	Brep secondBrep,
	double tolerance,
	bool manifoldOnly
)
```

**VB**<br />
``` VB
Public Shared Function CreateBooleanIntersection ( 
	firstBrep As Brep,
	secondBrep As Brep,
	tolerance As Double,
	manifoldOnly As Boolean
) As Brep()
```


#### Parameters
&nbsp;<dl><dt>firstBrep</dt><dd>Type: <a href="T_Rhino_Geometry_Brep">Rhino.Geometry.Brep</a><br />First Brep for boolean intersection.</dd><dt>secondBrep</dt><dd>Type: <a href="T_Rhino_Geometry_Brep">Rhino.Geometry.Brep</a><br />Second Brep for boolean intersection.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Tolerance to use for intersection operation.</dd><dt>manifoldOnly</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, non-manifold input breps are ignored.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a>[]<br />An array of Brep results or null on failure.

## Remarks
The solid orientation of the breps make a difference when calling this function

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="Overload_Rhino_Geometry_Brep_CreateBooleanIntersection">CreateBooleanIntersection Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />