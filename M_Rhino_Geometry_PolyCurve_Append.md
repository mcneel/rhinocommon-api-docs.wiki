# PolyCurve.Append Method (Arc)
 

Appends and matches the start of the arc to the end of polycurve. This function will fail if the polycurve is closed or if SegmentCount > 0 and the arc is closed.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool Append(
	Arc arc
)
```

**VB**<br />
``` VB
Public Function Append ( 
	arc As Arc
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>arc</dt><dd>Type: <a href="T_Rhino_Geometry_Arc">Rhino.Geometry.Arc</a><br />Arc segment to append.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_PolyCurve">PolyCurve Class</a><br /><a href="Overload_Rhino_Geometry_PolyCurve_Append">Append Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />