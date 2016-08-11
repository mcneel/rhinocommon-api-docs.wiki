# PlugIn.GetLicense Method (LicenseCapabilities, String, ValidateProductKeyDelegate)
 

Verifies that there is a valid product license for your plug-in, using the Rhino licensing system. If the plug-in is installed as a standalone node, the locally installed license will be validated. If the plug-in is installed as a network node, a loaner license will be requested by the system's assigned Zoo server. If the Zoo server finds and returns a license, then this license will be validated. If no license is found, then the user will be prompted to provide a license key, which will be validated.

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool GetLicense(
	LicenseCapabilities licenseCapabilities,
	string textMask,
	ValidateProductKeyDelegate validateDelegate
)
```

**VB**<br />
``` VB
Public Function GetLicense ( 
	licenseCapabilities As LicenseCapabilities,
	textMask As String,
	validateDelegate As ValidateProductKeyDelegate
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>licenseCapabilities</dt><dd>Type: <a href="T_Rhino_PlugIns_LicenseCapabilities">Rhino.PlugIns.LicenseCapabilities</a><br />In the event that a license was not found, or if the user wants to change the way your plug-in is licenses, then provide what capabilities your license has by using this enumeration flag.</dd><dt>textMask</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />In the event that the user needs to be asked for a license, then you can provide a text mask, which helps the user to distinguish between proper and improper user input of your license code. Note, if you do not want to use a text mask, then pass in a null value for this parameter. For more information on text masks, search MSDN for the System.Windows.Forms.MaskedTextBox class.</dd><dt>validateDelegate</dt><dd>Type: <a href="T_Rhino_PlugIns_ValidateProductKeyDelegate">Rhino.PlugIns.ValidateProductKeyDelegate</a><br />Since the Rhino licensing system knows nothing about your product license, you will need to validate the product license provided by the Rhino licensing system. This is done by supplying a callback function, or delegate, that can be called to perform the validation.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if a valid license was found. false otherwise.

## See Also


#### Reference
<a href="T_Rhino_PlugIns_PlugIn">PlugIn Class</a><br /><a href="Overload_Rhino_PlugIns_PlugIn_GetLicense">GetLicense Overload</a><br /><a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />