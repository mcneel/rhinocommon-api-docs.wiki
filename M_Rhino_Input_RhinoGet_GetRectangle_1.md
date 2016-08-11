# RhinoGet.GetRectangle Method (GetBoxMode, Point3d, IEnumerable(String), Point3d[])
 

Gets a 3d rectangle made up of four points.

**Namespace:**&nbsp;<a href="N_Rhino_Input">Rhino.Input</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Result GetRectangle(
	GetBoxMode mode,
	Point3d firstPoint,
	IEnumerable<string> prompts,
	out Point3d[] corners
)
```

**VB**<br />
``` VB
Public Shared Function GetRectangle ( 
	mode As GetBoxMode,
	firstPoint As Point3d,
	prompts As IEnumerable(Of String),
	<OutAttribute> ByRef corners As Point3d()
) As Result
```


#### Parameters
&nbsp;<dl><dt>mode</dt><dd>Type: <a href="T_Rhino_Input_GetBoxMode">Rhino.Input.GetBoxMode</a><br />A get box mode.</dd><dt>firstPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The first corner used. Pass Point3d.Unset if you do not want to set this.</dd><dt>prompts</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />Optional prompts to display while getting points. May be null.</dd><dt>corners</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a>[]<br />Corners of the rectangle in counter-clockwise order will be assigned to this out parameter during this call.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Commands_Result">Result</a><br />Commands.Result.Success if successful.

## See Also


#### Reference
<a href="T_Rhino_Input_RhinoGet">RhinoGet Class</a><br /><a href="Overload_Rhino_Input_RhinoGet_GetRectangle">GetRectangle Overload</a><br /><a href="N_Rhino_Input">Rhino.Input Namespace</a><br />