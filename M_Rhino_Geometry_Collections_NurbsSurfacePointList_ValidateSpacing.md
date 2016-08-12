# NurbsSurfacePointList.ValidateSpacing Method 
 

Simple check of distance between adjacent control points

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool ValidateSpacing(
	double closeTolerance,
	double stackTolerance,
	out IndexPair[] closeIndices,
	out IndexPair[] stackedIndices
)
```

**VB**<br />
``` VB
Public Function ValidateSpacing ( 
	closeTolerance As Double,
	stackTolerance As Double,
	<OutAttribute> ByRef closeIndices As IndexPair(),
	<OutAttribute> ByRef stackedIndices As IndexPair()
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>closeTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />\[Missing <param name="closeTolerance"/> documentation for "M:Rhino.Geometry.Collections.NurbsSurfacePointList.ValidateSpacing(System.Double,System.Double,Rhino.IndexPair[]@,Rhino.IndexPair[]@)"\]</dd><dt>stackTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />\[Missing <param name="stackTolerance"/> documentation for "M:Rhino.Geometry.Collections.NurbsSurfacePointList.ValidateSpacing(System.Double,System.Double,Rhino.IndexPair[]@,Rhino.IndexPair[]@)"\]</dd><dt>closeIndices</dt><dd>Type: <a href="T_Rhino_IndexPair">Rhino.IndexPair</a>[]<br />\[Missing <param name="closeIndices"/> documentation for "M:Rhino.Geometry.Collections.NurbsSurfacePointList.ValidateSpacing(System.Double,System.Double,Rhino.IndexPair[]@,Rhino.IndexPair[]@)"\]</dd><dt>stackedIndices</dt><dd>Type: <a href="T_Rhino_IndexPair">Rhino.IndexPair</a>[]<br />\[Missing <param name="stackedIndices"/> documentation for "M:Rhino.Geometry.Collections.NurbsSurfacePointList.ValidateSpacing(System.Double,System.Double,Rhino.IndexPair[]@,Rhino.IndexPair[]@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:Rhino.Geometry.Collections.NurbsSurfacePointList.ValidateSpacing(System.Double,System.Double,Rhino.IndexPair[]@,Rhino.IndexPair[]@)"\]

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_NurbsSurfacePointList">NurbsSurfacePointList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />