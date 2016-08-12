# Hatch.Create Method (IEnumerable(Curve), Int32, Double, Double)
 

**Note: This API is now obsolete.**

Constructs an array of <a href="T_Rhino_Geometry_Hatch">hatches</a> from a set of curves.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Use version that takes a tolerance parameter instead")]
public static Hatch[] Create(
	IEnumerable<Curve> curves,
	int hatchPatternIndex,
	double rotationRadians,
	double scale
)
```

**VB**<br />
``` VB
<ObsoleteAttribute("Use version that takes a tolerance parameter instead")>
Public Shared Function Create ( 
	curves As IEnumerable(Of Curve),
	hatchPatternIndex As Integer,
	rotationRadians As Double,
	scale As Double
) As Hatch()
```


#### Parameters
&nbsp;<dl><dt>curves</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Curve">Curve</a>)<br />An array, a list or any enumarable set of <a href="T_Rhino_Geometry_Curve">Curve</a>.</dd><dt>hatchPatternIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index of the hatch pattern in the document hatch pattern table.</dd><dt>rotationRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The relative rotation of the pattern.</dd><dt>scale</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A scaling factor.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Hatch">Hatch</a>[]<br />An array of hatches. The array might be empty on error.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>If curves is null.</td></tr></table>

## Version Information


####  
Supported in: 5D58w<br />Obsolete (compiler warning) in 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Hatch">Hatch Class</a><br /><a href="Overload_Rhino_Geometry_Hatch_Create">Create Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />