# Surface.Fit Method 
 

Fits a new surface through an existing surface.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Surface Fit(
	int uDegree,
	int vDegree,
	double fitTolerance
)
```

**VB**<br />
``` VB
Public Function Fit ( 
	uDegree As Integer,
	vDegree As Integer,
	fitTolerance As Double
) As Surface
```


#### Parameters
&nbsp;<dl><dt>uDegree</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />the output surface U degree. Must be bigger than 1.</dd><dt>vDegree</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />the output surface V degree. Must be bigger than 1.</dd><dt>fitTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The fitting tolerance.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Surface">Surface</a><br />A surface, or null on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />