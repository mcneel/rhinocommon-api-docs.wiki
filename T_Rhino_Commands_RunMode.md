# RunMode Enumeration
 

Provides enumerated constants for a command running mode. This is currently interactive or scripted.

**Namespace:**&nbsp;<a href="N_Rhino_Commands">Rhino.Commands</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum RunMode
```

**VB**<br />
``` VB
Public Enumeration RunMode
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Commands.RunMode.Interactive">**Interactive**</td><td>0</td><td>Can use dialogs for input. Must use message boxes to report serious error conditions.</td></tr><tr><td /><td target="F:Rhino.Commands.RunMode.Scripted">**Scripted**</td><td>1</td><td>All input must come from command line, GetPoint, GetObject, GetString, etc. Must use message boxes to report serious error conditions. Script mode gets used when a command is run with a hyphen (-) prefix.</td></tr></table>

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Commands">Rhino.Commands Namespace</a><br />