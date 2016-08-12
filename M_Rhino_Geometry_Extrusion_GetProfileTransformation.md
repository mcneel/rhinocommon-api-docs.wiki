# Extrusion.GetProfileTransformation Method 
 

Gets the transformation that maps the xy profile curve to its 3d location.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Transform GetProfileTransformation(
	double s
)
```

**VB**<br />
``` VB
Public Function GetProfileTransformation ( 
	s As Double
) As Transform
```


#### Parameters
&nbsp;<dl><dt>s</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />0.0 = starting profile 1.0 = ending profile.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Transform">Transform</a><br />A Transformation. The transform is Invalid on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Extrusion">Extrusion Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />