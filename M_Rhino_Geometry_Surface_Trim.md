# Surface.Trim Method 
 

Constructs a sub-surface that covers the specified UV trimming domain.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Surface Trim(
	Interval u,
	Interval v
)
```

**VB**<br />
``` VB
Public Function Trim ( 
	u As Interval,
	v As Interval
) As Surface
```


#### Parameters
&nbsp;<dl><dt>u</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />Domain of surface along U direction to include in the subsurface.</dd><dt>v</dt><dd>Type: <a href="T_Rhino_Geometry_Interval">Rhino.Geometry.Interval</a><br />Domain of surface along V direction to include in the subsurface.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Surface">Surface</a><br />SubSurface on success, null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />