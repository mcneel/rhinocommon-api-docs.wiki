# Command.GetCommandStack Method 
 

Determines if Rhino is currently running a command. Because Rhino allow for transparent commands (commands that can be run from inside of other commands), this method returns the total ids of active commands.

**Namespace:**&nbsp;<a href="N_Rhino_Commands">Rhino.Commands</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Guid[] GetCommandStack()
```

**VB**<br />
``` VB
Public Shared Function GetCommandStack As Guid()
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>[]<br />Ids of running commands or null if no commands are currently running. The "active" command is at the end of this list.

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Commands_Command">Command Class</a><br /><a href="N_Rhino_Commands">Rhino.Commands Namespace</a><br />