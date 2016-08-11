# ValidateProductKeyDelegate Delegate
 

Validates a product key or license.

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public delegate ValidateResult ValidateProductKeyDelegate(
	string productKey,
	out LicenseData licenseData
)
```

**VB**<br />
``` VB
Public Delegate Function ValidateProductKeyDelegate ( 
	productKey As String,
	<OutAttribute> ByRef licenseData As LicenseData
) As ValidateResult
```


#### Parameters
&nbsp;<dl><dt>productKey</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br /></dd><dt>licenseData</dt><dd>Type: <a href="T_Rhino_PlugIns_LicenseData">Rhino.PlugIns.LicenseData</a><br /></dd></dl>

#### Return Value
Type: <a href="T_Rhino_PlugIns_ValidateResult">ValidateResult</a>

## See Also


#### Reference
<a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />