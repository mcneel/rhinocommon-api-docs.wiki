# RhinoGet.GetOneObject Method (String, Boolean, GetObjectGeometryFilter, ObjRef)
 

Easy to use object getter.

**Namespace:**&nbsp;<a href="N_Rhino_Input">Rhino.Input</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Result GetOneObject(
	string prompt,
	bool acceptNothing,
	GetObjectGeometryFilter filter,
	out ObjRef objref
)
```

**VB**<br />
``` VB
Public Shared Function GetOneObject ( 
	prompt As String,
	acceptNothing As Boolean,
	filter As GetObjectGeometryFilter,
	<OutAttribute> ByRef objref As ObjRef
) As Result
```


#### Parameters
&nbsp;<dl><dt>prompt</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />command prompt.</dd><dt>acceptNothing</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if true, the user can press enter.</dd><dt>filter</dt><dd>Type: <a href="T_Rhino_Input_Custom_GetObjectGeometryFilter">Rhino.Input.Custom.GetObjectGeometryFilter</a><br />geometry filter to use when getting objects.</dd><dt>objref</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjRef">Rhino.DocObjects.ObjRef</a><br />result of the get. may be null.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Commands_Result">Result</a><br />Commands.Result.Success - got object Commands.Result.Nothing - user pressed enter Commands.Result.Cancel - user cancel object getting.

## Remarks
If you need options or more advanced user interface, then use GetObject class.

## See Also


#### Reference
<a href="T_Rhino_Input_RhinoGet">RhinoGet Class</a><br /><a href="Overload_Rhino_Input_RhinoGet_GetOneObject">GetOneObject Overload</a><br /><a href="N_Rhino_Input">Rhino.Input Namespace</a><br />