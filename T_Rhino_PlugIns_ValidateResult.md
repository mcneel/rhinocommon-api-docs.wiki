# ValidateResult Enumeration
 

ValidateProductKeyDelegate result code.

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public enum ValidateResult
```

**VB**<br />
``` VB
Public Enumeration ValidateResult
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.PlugIns.ValidateResult.Success">**Success**</td><td>1</td><td>The product key or license is validated successfully.</td></tr><tr><td /><td target="F:Rhino.PlugIns.ValidateResult.ErrorShowMessage">**ErrorShowMessage**</td><td>0</td><td>There was an error validating the product key or license, the license manager show an error message.</td></tr><tr><td /><td target="F:Rhino.PlugIns.ValidateResult.ErrorHideMessage">**ErrorHideMessage**</td><td>-1</td><td>There was an error validating the product key or license. The validating delegate will show an error message, not the license manager.</td></tr></table>

## See Also


#### Reference
<a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />