# RhinoGet.GetPointOnMesh Method (Guid, String, Boolean, Point3d)
 

Gets a point constrained to an existing mesh in the document.

**Namespace:**&nbsp;<a href="N_Rhino_Input">Rhino.Input</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Result GetPointOnMesh(
	Guid meshObjectId,
	string prompt,
	bool acceptNothing,
	out Point3d point
)
```

**VB**<br />
``` VB
Public Shared Function GetPointOnMesh ( 
	meshObjectId As Guid,
	prompt As String,
	acceptNothing As Boolean,
	<OutAttribute> ByRef point As Point3d
) As Result
```


#### Parameters
&nbsp;<dl><dt>meshObjectId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />An ID of a mesh in the document.</dd><dt>prompt</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Text prompt.</dd><dt>acceptNothing</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if nothing else should be accepted.</dd><dt>point</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />A point value will be assigned to this out parameter during this call.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Commands_Result">Result</a><br />A command result based on user choice.

## See Also


#### Reference
<a href="T_Rhino_Input_RhinoGet">RhinoGet Class</a><br /><a href="Overload_Rhino_Input_RhinoGet_GetPointOnMesh">GetPointOnMesh Overload</a><br /><a href="N_Rhino_Input">Rhino.Input Namespace</a><br />