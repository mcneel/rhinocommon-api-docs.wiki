# Curve.CreateBooleanUnion Method 
 

Calculates the boolean union of two or more closed, planar curves. Note, curves must be co-planar.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Curve[] CreateBooleanUnion(
	IEnumerable<Curve> curves
)
```

**VB**<br />
``` VB
Public Shared Function CreateBooleanUnion ( 
	curves As IEnumerable(Of Curve)
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>curves</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Curve">Curve</a>)<br />The co-planar curves to union.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />Result curves on success, empty array if no union could be calculated.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />