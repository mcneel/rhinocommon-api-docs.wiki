# PlugInLoadTime Enumeration
 

\[Missing <summary> documentation for "T:Rhino.PlugIns.PlugInLoadTime"\]

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public enum PlugInLoadTime
```

**VB**<br />
``` VB
Public Enumeration PlugInLoadTime
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.PlugIns.PlugInLoadTime.Disabled">**Disabled**</td><td>0</td><td>never load plug-in.</td></tr><tr><td /><td target="F:Rhino.PlugIns.PlugInLoadTime.AtStartup">**AtStartup**</td><td>1</td><td>Load when Rhino starts.</td></tr><tr><td /><td target="F:Rhino.PlugIns.PlugInLoadTime.WhenNeeded">**WhenNeeded**</td><td>2</td><td>(default) Load the first time a plug-in command used.</td></tr><tr><td /><td target="F:Rhino.PlugIns.PlugInLoadTime.WhenNeededIgnoreDockingBars">**WhenNeededIgnoreDockingBars**</td><td>6</td><td>Load the first time a plug-in command used NOT when restoring docking control bars.</td></tr><tr><td /><td target="F:Rhino.PlugIns.PlugInLoadTime.WhenNeededOrOptionsDialog">**WhenNeededOrOptionsDialog**</td><td>10</td><td>When a plug-in command is used or the options dialog is shown.</td></tr></table>

## See Also


#### Reference
<a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />