# RhinoApp.IsInstallationEvaluation Method 
 

If licenseType is an evaluation license, returns true. An evaluation license limits the ability of Rhino to save based on either the number of saves or a fixed period of time.

**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static bool IsInstallationEvaluation(
	Installation licenseType
)
```

**VB**<br />
``` VB
Public Shared Function IsInstallationEvaluation ( 
	licenseType As Installation
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>licenseType</dt><dd>Type: <a href="T_Rhino_ApplicationSettings_Installation">Rhino.ApplicationSettings.Installation</a><br />\[Missing <param name="licenseType"/> documentation for "M:Rhino.RhinoApp.IsInstallationEvaluation(Rhino.ApplicationSettings.Installation)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if licenseType is an evaluation license. false otherwise

## See Also


#### Reference
<a href="T_Rhino_RhinoApp">RhinoApp Class</a><br /><a href="N_Rhino">Rhino Namespace</a><br /><a href="T_Rhino_ApplicationSettings_Installation">Rhino.ApplicationSettings.Installation</a><br />