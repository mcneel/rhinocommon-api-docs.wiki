# Brep.CreateBooleanUnion Method (IEnumerable(Brep), Double, Boolean)
 

Compute the Boolean Union of a set of Breps.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Brep[] CreateBooleanUnion(
	IEnumerable<Brep> breps,
	double tolerance,
	bool manifoldOnly
)
```

**VB**<br />
``` VB
Public Shared Function CreateBooleanUnion ( 
	breps As IEnumerable(Of Brep),
	tolerance As Double,
	manifoldOnly As Boolean
) As Brep()
```


#### Parameters
&nbsp;<dl><dt>breps</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Brep">Brep</a>)<br />Breps to union.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Tolerance to use for union operation.</dd><dt>manifoldOnly</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, non-manifold input breps are ignored.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a>[]<br />An array of Brep results or null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="Overload_Rhino_Geometry_Brep_CreateBooleanUnion">CreateBooleanUnion Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />