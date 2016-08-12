# NurbsSurfaceKnotList.RemoveMultipleKnots Method 
 

Remove multiple knots from this surface

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int RemoveMultipleKnots(
	int minimumMultiplicity,
	int maximumMultiplicity,
	double tolerance
)
```

**VB**<br />
``` VB
Public Function RemoveMultipleKnots ( 
	minimumMultiplicity As Integer,
	maximumMultiplicity As Integer,
	tolerance As Double
) As Integer
```


#### Parameters
&nbsp;<dl><dt>minimumMultiplicity</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Remove knots with multiplicity >= minimumKnotMultiplicity</dd><dt>maximumMultiplicity</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Remove knots with multiplicity <= maximumKnotMultiplicity</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />When you remove knots, the shape of the surface is changed. If tolerance is RhinoMath.UnsetValue, any amount of change is permitted. If tolerance is >=0, the maximum distance between the input and output surface is restricted to be <= tolerance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />number of knots removed on success. 0 if no knots were removed

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_NurbsSurfaceKnotList">NurbsSurfaceKnotList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />