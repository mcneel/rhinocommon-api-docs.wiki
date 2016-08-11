# PolyCurve.Append Method (Curve)
 

Appends and matches the start of the curve to the end of polycurve. This function will fail if the PolyCurve is closed or if SegmentCount > 0 and the new segment is closed.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Append(
	Curve curve
)
```

**VB**<br />
``` VB
Public Function Append ( 
	curve As Curve
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>curve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Segment to append.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success, false on failure.

## See Also


#### Reference
<a href="T_Rhino_Geometry_PolyCurve">PolyCurve Class</a><br /><a href="Overload_Rhino_Geometry_PolyCurve_Append">Append Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />