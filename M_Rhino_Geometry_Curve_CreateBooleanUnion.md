# Curve.CreateBooleanUnion Method (IEnumerable(Curve))
 

**Note: This API is now obsolete.**

Calculates the boolean union of two or more closed, planar curves. Note, curves must be co-planar.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use version that takes tolerance as input")]
public static Curve[] CreateBooleanUnion(
	IEnumerable<Curve> curves
)
```

**VB**<br />
``` VB
<ObsoleteAttribute("Use version that takes tolerance as input")>
Public Shared Function CreateBooleanUnion ( 
	curves As IEnumerable(Of Curve)
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>curves</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Curve">Curve</a>)<br />The co-planar curves to union.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />Result curves on success, empty array if no union could be calculated.

## Version Information


####  
Supported in: 5D58w<br />Obsolete (compiler warning) in 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_CreateBooleanUnion">CreateBooleanUnion Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />