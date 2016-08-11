# LicenseData Properties
 

The <a href="T_Rhino_PlugIns_LicenseData">LicenseData</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_LicenseData_BuildType">BuildType</a></td><td>
The build of the product that this license work with. When your product requests a license from the Zoo, it will specify one of these build types.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_LicenseData_DateToExpire">DateToExpire</a></td><td>
The date and time the license is set to expire. This is provided by the plugin that validated the license. This time value should be in Coordinated Universal Time (UTC).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_LicenseData_LicenseCount">LicenseCount</a></td><td>
The number of instances supported by this license. This is provided by the plugin that validated the license.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_LicenseData_LicenseTitle">LicenseTitle</a></td><td>
The title of the license. This is provided by the plugin that validated the license. (e.g. "Rhinoceros 6.0 Commercial")</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_LicenseData_ProductIcon">ProductIcon</a></td><td>
The product's icon. This will displayed in the "license" page in the Options dialog. Note, this can be null. Note, LicenseData creates it's own copy of the icon.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_LicenseData_ProductLicense">ProductLicense</a></td><td>
The actual product license. This is provided by the plugin that validated the license.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_LicenseData_SerialNumber">SerialNumber</a></td><td>
The "for display only" product license. This is provided by the plugin that validated the license.</td></tr></table>&nbsp;
<a href="#licensedata-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_PlugIns_LicenseData">LicenseData Class</a><br /><a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />