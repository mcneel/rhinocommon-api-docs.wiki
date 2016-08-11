# LicenseUtils.CheckOutLicense Method 
 

Checks out a license that is on loan from a Zoo server on a permanent basis.

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static bool CheckOutLicense(
	Guid productId
)
```

**VB**<br />
``` VB
Public Shared Function CheckOutLicense ( 
	productId As Guid
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>productId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The Guid of the product that you want to check out.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the license was checked out successful. false if not successful or on error.

## See Also


#### Reference
<a href="T_Rhino_PlugIns_LicenseUtils">LicenseUtils Class</a><br /><a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />