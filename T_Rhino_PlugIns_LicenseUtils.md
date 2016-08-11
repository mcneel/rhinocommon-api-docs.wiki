# LicenseUtils Class
 

License Manager Utilities.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.PlugIns.LicenseUtils<br />
**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static class LicenseUtils
```

**VB**<br />
``` VB
Public NotInheritable Class LicenseUtils
```

The LicenseUtils type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_LicenseUtils_AskUserForLicense">AskUserForLicense</a></td><td>
This version of Rhino.PlugIns.LicenseUtils.AskUserForLicense is used by Rhino C++ plug-ins.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_LicenseUtils_CheckInLicense">CheckInLicense</a></td><td>
Checks in a previously checked out license to the Zoo server from which it was checked out.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_LicenseUtils_CheckOutLicense">CheckOutLicense</a></td><td>
Checks out a license that is on loan from a Zoo server on a permanent basis.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_LicenseUtils_ConvertLicense">ConvertLicense</a></td><td>
Converts a product license from a standalone node to a network node.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_LicenseUtils_DeleteLicense">DeleteLicense</a></td><td>
Deletes a license along with its license file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_LicenseUtils_Echo">Echo</a></td><td>
Test connectivity with the Zoo.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_LicenseUtils_GetLicense_1">GetLicense(Int32, ValidateProductKeyDelegate)</a></td><td>
This version of Rhino.PlugIns.LicenseUtils.GetLicense is used by Rhino C++ plug-ins.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_LicenseUtils_GetLicense">GetLicense(ValidateProductKeyDelegate, Int32, String)</a></td><td>
This version of Rhino.PlugIns.LicenseUtils.GetLicense is used by Rhino C++ plug-ins.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_LicenseUtils_GetLicenseCapabilities">GetLicenseCapabilities</a></td><td>
Converts an integer to a LicenseCapabilities flag</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_LicenseUtils_GetLicenseStatus">GetLicenseStatus</a></td><td>
Returns the current status of every license for ui purposes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_LicenseUtils_GetLicenseType">GetLicenseType</a></td><td>
Returns the contentType of a specified product license</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_LicenseUtils_GetOneLicenseStatus">GetOneLicenseStatus</a></td><td>
Returns the current status of a license for ui purposes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_LicenseUtils_Initialize">Initialize</a></td><td>
Initializes the license manager.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_LicenseUtils_IsCheckOutEnabled">IsCheckOutEnabled</a></td><td>
Returns whether or not license checkout is enabled.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_LicenseUtils_LicenseOptionsHandler">LicenseOptionsHandler</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_LicenseUtils_ReturnLicense_1">ReturnLicense(Guid)</a></td><td>
OBSOLETE - REMOVE WHEN POSSIBLE.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_LicenseUtils_ReturnLicense">ReturnLicense(ValidateProductKeyDelegate)</a></td><td>
This (internal) version of Rhino.PlugIns.LicenseUtils.ReturnLicense is used is used by Rhino C++ plug-ins.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_LicenseUtils_ShowBuyLicenseUi">ShowBuyLicenseUi</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_LicenseUtils_ShowLicenseValidationUi">ShowLicenseValidationUi</a></td><td>
ShowLicenseValidationUi</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_LicenseUtils_ShowRhinoExpiredMessage">ShowRhinoExpiredMessage</a></td><td>
Show Rhino or Beta expired message</td></tr></table>&nbsp;
<a href="#licenseutils-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />