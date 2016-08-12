# Brep.CreateShell Method 
 

Creates a hollowed out shell from a solid Brep. Function only operates on simple, solid, manifold Breps.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Brep[] CreateShell(
	Brep brep,
	IEnumerable<int> facesToRemove,
	double distance,
	double tolerance
)
```

**VB**<br />
``` VB
Public Shared Function CreateShell ( 
	brep As Brep,
	facesToRemove As IEnumerable(Of Integer),
	distance As Double,
	tolerance As Double
) As Brep()
```


#### Parameters
&nbsp;<dl><dt>brep</dt><dd>Type: <a href="T_Rhino_Geometry_Brep">Rhino.Geometry.Brep</a><br />The solid Brep to shell.</dd><dt>facesToRemove</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />The indices of the Brep faces to remove. These surfaces are removed and the remainder is offset inward, using the outer parts of the removed surfaces to join the inner and outer parts.</dd><dt>distance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The distance, or thickness, for the shell. This is a signed distance value with respect to face normals and flipped faces.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The offset tolerane. When in doubt, use the document's absolute tolerance.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a>[]<br />An array of Brep results or null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />