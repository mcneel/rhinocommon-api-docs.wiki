# ClipboardState Enumeration
 

Defines enumerated constant values for diferent behaviour that is related to clipboard data.

**Namespace:**&nbsp;<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public enum ClipboardState
```

**VB**<br />
``` VB
Public Enumeration ClipboardState
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.ApplicationSettings.ClipboardState.KeepData">**KeepData**</td><td>0</td><td>Always keep clipboard data, regardless of size and never prompt the user.</td></tr><tr><td /><td target="F:Rhino.ApplicationSettings.ClipboardState.DeleteData">**DeleteData**</td><td>1</td><td>Always delete clipboard data, regardless of size and never prompt the user.</td></tr><tr><td /><td target="F:Rhino.ApplicationSettings.ClipboardState.PromptWhenBig">**PromptWhenBig**</td><td>2</td><td>Prompt user when clipboard memory is large.</td></tr></table>

## See Also


#### Reference
<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings Namespace</a><br />