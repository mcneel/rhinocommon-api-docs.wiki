# RhinoApp Class
 

.NET RhinoApp is parallel to C++ CRhinoApp.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.RhinoApp<br />
**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static class RhinoApp
```

**VB**<br />
``` VB
Public NotInheritable Class RhinoApp
```

The RhinoApp type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_BuildDate">BuildDate</a></td><td>
Gets the build date.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_CommandHistoryWindowText">CommandHistoryWindowText</a></td><td>
Text in Rhino's command history window.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_CommandPrompt">CommandPrompt</a></td><td>
Rhino command prompt.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_CurrentRhinoId">CurrentRhinoId</a></td><td>
Gets the current ID of Rhino.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_DaysUntilExpiration">DaysUntilExpiration</a></td><td>
Returns number of days until license expires. Zero when license is expired. Raises InvalidLicenseTypeException if LicenseExpires would return false.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_ExeServiceRelease">ExeServiceRelease</a></td><td>
Service release version of Rhino executable (0, 1, 2, ...) The integer is the service release number of Rhino. For example, this function returns "0" if Rhino V4SR0 is running and returns "1" if Rhino V4SR1 is running.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_ExeVersion">ExeVersion</a></td><td>
Major version of Rhino executable 4, 5, ...</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_InstallationType">InstallationType</a></td><td>
Gets the product installation type, as seen in Rhino's ABOUT dialog box.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_InvokeRequired">InvokeRequired</a></td><td>
Returns true if we are currently not running on the main user interface thread</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_IsLicenseValidated">IsLicenseValidated</a></td><td>
Returns true if the license is validated false otherwise</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_IsRunningAutomated">IsRunningAutomated</a></td><td>
Is Rhino currently being executed through automation</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_LicenseExpires">LicenseExpires</a></td><td>
Returns true if the license will expire false otherwise</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_LicenseSavesLeft">LicenseSavesLeft</a></td><td>
Returns number of saves left in save-limited Evaluation. Zero when evaluation is expired. Raises InvalidLicenseTypeException if LicenseType != EvaluationSaveLimited</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_Name">Name</a></td><td>
Gets the application name.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_NodeType">NodeType</a></td><td>
Gets license the node type.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_Rhino2Id">Rhino2Id</a></td><td>
Gets the ID of Rhino 2.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_Rhino3Id">Rhino3Id</a></td><td>
Gets the ID of Rhino 3.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_Rhino4Id">Rhino4Id</a></td><td>
Gets the ID of Rhino 4.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_Rhino5Id">Rhino5Id</a></td><td>
Gets the ID of Rhino 5.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_SdkServiceRelease">SdkServiceRelease</a></td><td>
Rhino SDK 9 digit SDK service release number in the form YYYYMMDDn Service service release of the Rhino SDK supported by this executable. Rhino will only load plug-ins that require a service release of <= this release number. For example, SR1 will load all plug-ins made with any SDK released up through and including the SR1 SDK. But, SR1 will not load a plug-in built using the SR2 SDK. If an "old" Rhino tries to load a "new" plug-in, the user is told that they have to get a free Rhino.exe update in order for the plug-in to load. Rhino.exe updates are available from http://www.rhino3d.com.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_SdkVersion">SdkVersion</a></td><td>
Rhino SDK 9 digit SDK version number in the form YYYYMMDDn Rhino will only load plug-ins that were build with exactly the same version of the SDK.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_SerialNumber">SerialNumber</a></td><td>
Gets the product serial number, as seen in Rhino's ABOUT dialog box.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_ToolbarFiles">ToolbarFiles</a></td><td>
Collection of currently open toolbar files in the application</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_ValidationGracePeriodDaysLeft">ValidationGracePeriodDaysLeft</a></td><td>
Returns number of days within which validation must occur. Zero when validation grace period has expired. Raises InvalidLicenseTypeException if LicenseType is one of: EvaluationSaveLimited EvaluationTimeLimited Viewer Unknown</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_Version">Version</a></td><td>
File version of the main Rhino process</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_RhinoApp_VersionControlRevision">VersionControlRevision</a></td><td>
McNeel version control revision identifier at the time this version of Rhino was built.</td></tr></table>&nbsp;
<a href="#rhinoapp-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_AskUserForRhinoLicense">AskUserForRhinoLicense</a></td><td>
Display UI asking the user to enter a license for Rhino or use one from the Zoo.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_ClearCommandHistoryWindow">ClearCommandHistoryWindow</a></td><td>
Clear the text in Rhino's command history window.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_ExecuteCommand">ExecuteCommand</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_Exit">Exit</a></td><td>
Exits, or closes, Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_GetDataDirectory">GetDataDirectory(Boolean, Boolean)</a></td><td>
Gets the data directory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_GetDataDirectory_1">GetDataDirectory(Boolean, Boolean, String)</a></td><td>
Gets the data directory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_GetPlugInObject">GetPlugInObject(Guid)</a></td><td>
Gets the object that is returned by PlugIn.GetPlugInObject for a given plug-in. This function attempts to find and load a plug-in with a given Id. When a plug-in is found, it's GetPlugInObject function is called and the result is returned here. Note the plug-in must have already been installed in Rhino or the plug-in manager will not know where to look for a plug-in with a matching id.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_GetPlugInObject_1">GetPlugInObject(String)</a></td><td>
Gets the object that is returned by PlugIn.GetPlugInObject for a given plug-in. This function attempts to find and load a plug-in with a given name. When a plug-in is found, it's GetPlugInObject function is called and the result is returned here. Note the plug-in must have already been installed in Rhino or the plug-in manager will not know where to look for a plug-in with a matching name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_InvokeOnUiThread">InvokeOnUiThread</a></td><td></td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_IsInstallationBeta">IsInstallationBeta</a></td><td>
If licenseType is a beta license, returns true. A beta license grants full use of the product during the pre-release development period.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_IsInstallationCommercial">IsInstallationCommercial</a></td><td>
If licenseType is a commercial license, returns true. A commercial license grants full use of the product.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_IsInstallationEvaluation">IsInstallationEvaluation</a></td><td>
If licenseType is an evaluation license, returns true. An evaluation license limits the ability of Rhino to save based on either the number of saves or a fixed period of time.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_MainWindowHandle">MainWindowHandle</a></td><td>
Gets the WindowHandle of the Rhino main window.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_ReleaseMouseCapture">ReleaseMouseCapture</a></td><td>
Releases the mouse capture.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_RunScript">RunScript(String, Boolean)</a></td><td>
Runs a Rhino command script.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_RunScript_1">RunScript(String, String, Boolean)</a></td><td>
Runs a Rhino command script.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_SendKeystrokes">SendKeystrokes</a></td><td>
Sends a string of printable characters, including spaces, to Rhino's command line.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_SetCommandPrompt">SetCommandPrompt(String)</a></td><td>
Set Rhino command prompt.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_SetCommandPrompt_1">SetCommandPrompt(String, String)</a></td><td>
Sets the command prompt in Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_SetFocusToMainWindow">SetFocusToMainWindow</a></td><td>
Sets the focus to the main window.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_Wait">Wait</a></td><td>
Pauses to keep Windows message pump alive so views will update and windows will repaint.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_Write">Write(String)</a></td><td>
Print formatted text in the command window.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_Write_1">Write(String, Object)</a></td><td>
Print formatted text in the command window.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_Write_2">Write(String, Object, Object)</a></td><td>
Print formatted text in the command window.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_Write_3">Write(String, Object, Object, Object)</a></td><td>
Print formatted text in the command window.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_WriteLine">WriteLine()</a></td><td>
Print a newline in the command window.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_RhinoApp_WriteLine_1">WriteLine(String)</a></td><td>
Print text in the command window.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_RhinoApp_WriteLine_2">WriteLine(String, Object)</a></td><td>
Print formatted text with a newline in the command window.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_WriteLine_3">WriteLine(String, Object, Object)</a></td><td>
Print formatted text with a newline in the command window.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoApp_WriteLine_4">WriteLine(String, Object, Object, Object)</a></td><td>
Print formatted text with a newline in the command window.</td></tr></table>&nbsp;
<a href="#rhinoapp-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_RhinoApp_AppSettingsChanged">AppSettingsChanged</a></td><td>
Is raised when settings are changed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_RhinoApp_Closing">Closing</a></td><td>
Is raised when the application is about to close.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_RhinoApp_EscapeKeyPressed">EscapeKeyPressed</a></td><td>
Can add or removed delegates that are raised when the escape key is clicked.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_RhinoApp_Idle">Idle</a></td><td>
Occurs when the application finishes processing and is about to enter the idle state</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_RhinoApp_Initialized">Initialized</a></td><td>
Is raised when the apllication is fully initialized.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_RhinoApp_KeyboardEvent">KeyboardEvent</a></td><td>
Can add or removed delegates that are raised by a keyboard event.</td></tr></table>&nbsp;
<a href="#rhinoapp-class">Back to Top</a>

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino">Rhino Namespace</a><br />