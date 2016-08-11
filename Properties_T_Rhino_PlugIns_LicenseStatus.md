# LicenseStatus Properties
 

The <a href="T_Rhino_PlugIns_LicenseStatus">LicenseStatus</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_LicenseStatus_BuildType">BuildType</a></td><td>
The build contentType of the product, where: 100 = A release build, either commercical, education, nfr, etc. 200 = A evaluation build 300 = A beta build, such as a wip.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_LicenseStatus_CheckOutExpirationDate">CheckOutExpirationDate</a></td><td>
The date and time the checked out license will expire. Note, this is only set if m_license_type = LicenceType.Standalone and if "limited license checkout" was enabled on the Zoo server. Note, date and time is in local time coordinates.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_LicenseStatus_ExpirationDate">ExpirationDate</a></td><td>
The date and time the license will expire. This value can be null if: 1.) The license contentType is "Standalone" and the license does not expire. 2.) The license contentType is "Network". 3.) The license contentType is "NetworkCheckedOut" and the checkout does not expire Note, date and time is in local time coordinates.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_LicenseStatus_LicenseTitle">LicenseTitle</a></td><td>
The title of the license. (e.g. "Rhinoceros 6.0 Commercial")</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_LicenseStatus_LicenseType">LicenseType</a></td><td>
The license contentType. (e.g. Standalone, Network, etc.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_LicenseStatus_ProductIcon">ProductIcon</a></td><td>
The product's icon. Note, this can be null.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_LicenseStatus_ProductId">ProductId</a></td><td>
The id of the product or plugin.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_LicenseStatus_RegisteredOrganization">RegisteredOrganization</a></td><td>
The registered organization of the product (e.g. "Robert McNeel and Associates")</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_LicenseStatus_RegisteredOwner">RegisteredOwner</a></td><td>
The registered owner of the product. (e.g. "Dale Fugier")</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_LicenseStatus_SerialNumber">SerialNumber</a></td><td>
The "for display only" product license or serial number.</td></tr></table>&nbsp;
<a href="#licensestatus-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_PlugIns_LicenseStatus">LicenseStatus Class</a><br /><a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />