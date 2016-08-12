# Surface.Evaluate Method 
 

Evaluates a surface mathematically.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool Evaluate(
	double u,
	double v,
	int numberDerivatives,
	out Point3d point,
	out Vector3d[] derivatives
)
```

**VB**<br />
``` VB
Public Function Evaluate ( 
	u As Double,
	v As Double,
	numberDerivatives As Integer,
	<OutAttribute> ByRef point As Point3d,
	<OutAttribute> ByRef derivatives As Vector3d()
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>u</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A U parameter.</dd><dt>v</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />A V parameter.</dd><dt>numberDerivatives</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of derivatives.</dd><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />A point. This out parameter will be assigned during this call.</dd><dt>derivatives</dt><dd>Type: <a href="T_Rhino_Geometry_Vector3d">Rhino.Geometry.Vector3d</a>[]<br />A vector array. This out parameter will be assigned during this call. This can be null.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the operation succeeded; false otherwise.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />