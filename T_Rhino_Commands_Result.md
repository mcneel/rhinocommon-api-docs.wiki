# Result Enumeration
 

Defines enumerated constant values for several command result types.

**Namespace:**&nbsp;<a href="N_Rhino_Commands">Rhino.Commands</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public enum Result
```

**VB**<br />
``` VB
Public Enumeration Result
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Commands.Result.Success">**Success**</td><td>0</td><td>Command worked.</td></tr><tr><td /><td target="F:Rhino.Commands.Result.Cancel">**Cancel**</td><td>1</td><td>User canceled command.</td></tr><tr><td /><td target="F:Rhino.Commands.Result.Nothing">**Nothing**</td><td>2</td><td>Command did nothing but cancel was not pressed.</td></tr><tr><td /><td target="F:Rhino.Commands.Result.Failure">**Failure**</td><td>3</td><td>Command failed (bad input, computational problem, etc.)</td></tr><tr><td /><td target="F:Rhino.Commands.Result.UnknownCommand">**UnknownCommand**</td><td>4</td><td>Command not found (user probably had a typo in command name).</td></tr><tr><td /><td target="F:Rhino.Commands.Result.CancelModelessDialog">**CancelModelessDialog**</td><td>5</td><td>Commands canceled and modeless dialog.</td></tr><tr><td /><td target="F:Rhino.Commands.Result.ExitRhino">**ExitRhino**</td><td>268435455</td><td>exit RhinoCommon.</td></tr></table>

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Commands">Rhino.Commands Namespace</a><br />