# RhinoGet.GetAngle Method 
 

Allows user to interactively pick an angle

**Namespace:**&nbsp;<a href="N_Rhino_Input">Rhino.Input</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Result GetAngle(
	string commandPrompt,
	Point3d basePoint,
	Point3d referencePoint,
	double defaultAngleRadians,
	out double angleRadians
)
```

**VB**<br />
``` VB
Public Shared Function GetAngle ( 
	commandPrompt As String,
	basePoint As Point3d,
	referencePoint As Point3d,
	defaultAngleRadians As Double,
	<OutAttribute> ByRef angleRadians As Double
) As Result
```


#### Parameters
&nbsp;<dl><dt>commandPrompt</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />if null, a default prompt will be displayed</dd><dt>basePoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />\[Missing <param name="basePoint"/> documentation for "M:Rhino.Input.RhinoGet.GetAngle(System.String,Rhino.Geometry.Point3d,Rhino.Geometry.Point3d,System.Double,System.Double@)"\]</dd><dt>referencePoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />\[Missing <param name="referencePoint"/> documentation for "M:Rhino.Input.RhinoGet.GetAngle(System.String,Rhino.Geometry.Point3d,Rhino.Geometry.Point3d,System.Double,System.Double@)"\]</dd><dt>defaultAngleRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />\[Missing <param name="defaultAngleRadians"/> documentation for "M:Rhino.Input.RhinoGet.GetAngle(System.String,Rhino.Geometry.Point3d,Rhino.Geometry.Point3d,System.Double,System.Double@)"\]</dd><dt>angleRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />\[Missing <param name="angleRadians"/> documentation for "M:Rhino.Input.RhinoGet.GetAngle(System.String,Rhino.Geometry.Point3d,Rhino.Geometry.Point3d,System.Double,System.Double@)"\]</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Commands_Result">Result</a><br />\[Missing <returns> documentation for "M:Rhino.Input.RhinoGet.GetAngle(System.String,Rhino.Geometry.Point3d,Rhino.Geometry.Point3d,System.Double,System.Double@)"\]

## See Also


#### Reference
<a href="T_Rhino_Input_RhinoGet">RhinoGet Class</a><br /><a href="N_Rhino_Input">Rhino.Input Namespace</a><br />