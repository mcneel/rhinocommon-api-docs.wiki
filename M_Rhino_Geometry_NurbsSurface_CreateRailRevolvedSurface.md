# NurbsSurface.CreateRailRevolvedSurface Method 
 

Constructs a railed Surface-of-Revolution.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static NurbsSurface CreateRailRevolvedSurface(
	Curve profile,
	Curve rail,
	Line axis,
	bool scaleHeight
)
```

**VB**<br />
``` VB
Public Shared Function CreateRailRevolvedSurface ( 
	profile As Curve,
	rail As Curve,
	axis As Line,
	scaleHeight As Boolean
) As NurbsSurface
```


#### Parameters
&nbsp;<dl><dt>profile</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Profile curve for revolution.</dd><dt>rail</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Rail curve for revolution.</dd><dt>axis</dt><dd>Type: <a href="T_Rhino_Geometry_Line">Rhino.Geometry.Line</a><br />Axis of revolution.</dd><dt>scaleHeight</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, surface will be locally scaled.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_NurbsSurface">NurbsSurface</a><br />A NurbsSurface or null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_NurbsSurface">NurbsSurface Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />