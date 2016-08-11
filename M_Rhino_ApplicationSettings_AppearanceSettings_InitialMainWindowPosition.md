# AppearanceSettings.InitialMainWindowPosition Method 
 

Location where the Main Rhino window attempts to show when the application is first started.

**Namespace:**&nbsp;<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static bool InitialMainWindowPosition(
	out Rectangle bounds
)
```

**VB**<br />
``` VB
Public Shared Function InitialMainWindowPosition ( 
	<OutAttribute> ByRef bounds As Rectangle
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>bounds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">System.Drawing.Rectangle</a><br />The rectangle in which the main window attempts to shows is assigned to this out parameter during the call.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />false if the information could not be retrieved.

## See Also


#### Reference
<a href="T_Rhino_ApplicationSettings_AppearanceSettings">AppearanceSettings Class</a><br /><a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings Namespace</a><br />