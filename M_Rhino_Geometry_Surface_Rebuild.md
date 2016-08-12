# Surface.Rebuild Method 
 

Rebuilds an existing surface to a given degree and point count.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public NurbsSurface Rebuild(
	int uDegree,
	int vDegree,
	int uPointCount,
	int vPointCount
)
```

**VB**<br />
``` VB
Public Function Rebuild ( 
	uDegree As Integer,
	vDegree As Integer,
	uPointCount As Integer,
	vPointCount As Integer
) As NurbsSurface
```


#### Parameters
&nbsp;<dl><dt>uDegree</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />the output surface u degree.</dd><dt>vDegree</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />the output surface u degree.</dd><dt>uPointCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of points in the output surface u direction. Must be bigger than uDegree (maximum value is 1000)</dd><dt>vPointCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of points in the output surface v direction. Must be bigger than vDegree (maximum value is 1000)</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_NurbsSurface">NurbsSurface</a><br />new rebuilt surface on success. null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />