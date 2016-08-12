# RhinoApp.AskUserForRhinoLicense Method 
 

Display UI asking the user to enter a license for Rhino or use one from the Zoo.

**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool AskUserForRhinoLicense(
	bool standAlone,
	Object parentWindow
)
```

**VB**<br />
``` VB
Public Shared Function AskUserForRhinoLicense ( 
	standAlone As Boolean,
	parentWindow As Object
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>standAlone</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />True to ask for a stand-alone license, false to ask the user for a license from the Zoo</dd><dt>parentWindow</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Parent window for the user interface dialog.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:Rhino.RhinoApp.AskUserForRhinoLicense(System.Boolean,System.Object)"\]

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_RhinoApp">RhinoApp Class</a><br /><a href="N_Rhino">Rhino Namespace</a><br />