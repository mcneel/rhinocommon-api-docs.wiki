# LicenseCapabilities Enumeration
 

Controls the buttons that will appear on the license notification window that is displayed if a license for the requesting product is not found. Note, the "Close" button will always be displayed.

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum LicenseCapabilities
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration LicenseCapabilities
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.PlugIns.LicenseCapabilities.NoCapabilities">**NoCapabilities**</td><td>0</td><td>Only the "Close" button will be displayed</td></tr><tr><td /><td target="F:Rhino.PlugIns.LicenseCapabilities.CanBePurchased">**CanBePurchased**</td><td>1</td><td>Shows "Buy a license" button</td></tr><tr><td /><td target="F:Rhino.PlugIns.LicenseCapabilities.CanBeSpecified">**CanBeSpecified**</td><td>2</td><td>Shows ""Enter a license" and "Use a Zoo" buttons</td></tr><tr><td /><td target="F:Rhino.PlugIns.LicenseCapabilities.CanBeEvaluated">**CanBeEvaluated**</td><td>4</td><td>Shows "Evaluate" button</td></tr><tr><td /><td target="F:Rhino.PlugIns.LicenseCapabilities.EvaluationIsExpired">**EvaluationIsExpired**</td><td>8</td><td>Shows "Evaluate" button disabled</td></tr></table>

## See Also


#### Reference
<a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />