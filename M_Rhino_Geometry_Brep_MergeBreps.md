# Brep.MergeBreps Method 
 

Combines two or more breps into one. A merge is like a boolean union that keeps the inside pieces. This function creates non-manifold Breps which in general are unusual in Rhino. You may want to consider using JoinBreps or CreateBooleanUnion functions instead.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Brep MergeBreps(
	IEnumerable<Brep> brepsToMerge,
	double tolerance
)
```

**VB**<br />
``` VB
Public Shared Function MergeBreps ( 
	brepsToMerge As IEnumerable(Of Brep),
	tolerance As Double
) As Brep
```


#### Parameters
&nbsp;<dl><dt>brepsToMerge</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Brep">Brep</a>)<br />must contain more than one Brep.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />the tolerance to use when merging.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a><br />Single merged Brep on success. Null on error.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br /><a href="M_Rhino_Geometry_Brep_JoinBreps">Brep.JoinBreps(IEnumerable(Brep), Double)</a><br />