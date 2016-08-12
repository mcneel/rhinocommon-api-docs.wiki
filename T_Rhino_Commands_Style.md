# Style Enumeration
 

Defines bitwise mask flags for different styles of commands, such as Hidden or DoNotRepeat.

**Namespace:**&nbsp;<a href="N_Rhino_Commands">Rhino.Commands</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum Style
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration Style
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.Commands.Style.None">**None**</td><td>0</td><td>No flag is defined.</td></tr><tr><td /><td target="F:Rhino.Commands.Style.Hidden">**Hidden**</td><td>1</td><td>Also known as a "test" command. The command name does not auto-complete when typed on the command line an is therefore not discoverable. Useful for writing commands that users don't normally have access to.</td></tr><tr><td /><td target="F:Rhino.Commands.Style.ScriptRunner">**ScriptRunner**</td><td>2</td><td>For commands that want to run scripts as if they were typed at the command line (like RhinoScript's RunScript command)</td></tr><tr><td /><td target="F:Rhino.Commands.Style.Transparent">**Transparent**</td><td>4</td><td>Transparent commands can be run inside of other commands. The command does not modify the contents of the model's geometry in any way. Examples of transparent commands include commands that change views and toggle snap states. Any command that adds or deletes, a view cannot be transparent.</td></tr><tr><td /><td target="F:Rhino.Commands.Style.DoNotRepeat">**DoNotRepeat**</td><td>8</td><td>The command should not be repeated by pressing "ENTER" immediately after the command finishes.</td></tr><tr><td /><td target="F:Rhino.Commands.Style.NotUndoable">**NotUndoable**</td><td>16</td><td>By default, all commands are undoable.</td></tr></table>

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Commands">Rhino.Commands Namespace</a><br />