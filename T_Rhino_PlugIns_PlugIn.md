# PlugIn Class
 

\[Missing <summary> documentation for "T:Rhino.PlugIns.PlugIn"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.PlugIns.PlugIn<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_PlugIns_DigitizerPlugIn">Rhino.PlugIns.DigitizerPlugIn</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_PlugIns_FileExportPlugIn">Rhino.PlugIns.FileExportPlugIn</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_PlugIns_FileImportPlugIn">Rhino.PlugIns.FileImportPlugIn</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_PlugIns_RenderPlugIn">Rhino.PlugIns.RenderPlugIn</a><br />
**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class PlugIn
```

**VB**<br />
``` VB
Public Class PlugIn
```

The PlugIn type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_PlugIns_PlugIn__ctor">PlugIn</a></td><td>
Initializes a new instance of the PlugIn class</td></tr></table>&nbsp;
<a href="#plugin-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_PlugIn_Assembly">Assembly</a></td><td>
Source assembly for this plug-in.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_PlugIn_Id">Id</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_PlugIns_PlugIn_InstalledPlugInCount">InstalledPlugInCount</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_PlugIn_LoadAtStartup">LoadAtStartup</a></td><td> **Obsolete. **</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_PlugIn_LoadTime">LoadTime</a></td><td>
Plug-ins are typically loaded on demand when they are first needed. You can change this behavior to load the plug-in at during different stages in time by overriding this property.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_PlugIn_Name">Name</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_PlugIn_Settings">Settings</a></td><td>
Persistent plug-in settings.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_PlugIn_SettingsDirectory">SettingsDirectory</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_PlugIn_SettingsDirectoryAllUsers">SettingsDirectoryAllUsers</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_PlugIns_PlugIn_Version">Version</a></td><td /></tr></table>&nbsp;
<a href="#plugin-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_PlugIns_PlugIn_AskUserForLicense">AskUserForLicense</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_PlugIns_PlugIn_CommandSettings">CommandSettings</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_PlugIns_PlugIn_CreateCommands">CreateCommands</a></td><td>
Called right after plug-in is created and is responsible for creating all of the commands in a given plug-in. The base class implementation Constructs an instance of every publicly exported command class in your plug-in's assembly.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_PlugIns_PlugIn_DocumentPropertiesDialogPages">DocumentPropertiesDialogPages</a></td><td>
Override this function if you want to extend the document properties sections of the options dialog. This function is called whenever the user brings up the Options dialog.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_PlugIn_Find">Find(Guid)</a></td><td>
Finds the plug-in instance that was loaded from a given plug-in Id.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_PlugIn_Find_1">Find(Assembly)</a></td><td>
Finds the plug-in instance that was loaded from a given assembly.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_PlugIns_PlugIn_GetCommands">GetCommands</a></td><td>
All of the commands associated with this plug-in.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_PlugIn_GetEnglishCommandNames">GetEnglishCommandNames</a></td><td>
Gets names of all "non-test" commands for a given plug-in.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_PlugIn_GetInstalledPlugInFolders">GetInstalledPlugInFolders</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_PlugIn_GetInstalledPlugInNames">GetInstalledPlugInNames()</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_PlugIn_GetInstalledPlugInNames_1">GetInstalledPlugInNames(PlugInType, Boolean, Boolean)</a></td><td>
Gets a list of installed plug-in names. The list can be restricted by some filters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_PlugIn_GetInstalledPlugIns">GetInstalledPlugIns</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_PlugIns_PlugIn_GetLicense">GetLicense(LicenseBuildType, ValidateProductKeyDelegate)</a></td><td>
Verifies that there is a valid product license for your plug-in, using the Rhino licensing system. If the plug-in is installed as a standalone node, the locally installed license will be validated. If the plug-in is installed as a network node, a loaner license will be requested by the system's assigned Zoo server. If the Zoo server finds and returns a license, then this license will be validated. If no license is found, then the user will be prompted to provide a license key, which will be validated.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_PlugIns_PlugIn_GetLicense_1">GetLicense(LicenseCapabilities, String, ValidateProductKeyDelegate)</a></td><td>
Verifies that there is a valid product license for your plug-in, using the Rhino licensing system. If the plug-in is installed as a standalone node, the locally installed license will be validated. If the plug-in is installed as a network node, a loaner license will be requested by the system's assigned Zoo server. If the Zoo server finds and returns a license, then this license will be validated. If no license is found, then the user will be prompted to provide a license key, which will be validated.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_PlugIns_PlugIn_GetLicenseOwner">GetLicenseOwner</a></td><td>
Get the customer name and organization used when entering the product license.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_PlugIn_GetLoadProtection">GetLoadProtection</a></td><td>
Get load protection state for a plug-in</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_PlugIns_PlugIn_GetPlugInObject">GetPlugInObject</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_PlugIn_IdFromName">IdFromName</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_PlugIn_IdFromPath">IdFromPath</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_PlugIn_LoadPlugIn">LoadPlugIn</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_PlugIn_NameFromPath">NameFromPath</a></td><td>
Gets a plug-in name for an installed plug-in given the path to that plug-in.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_PlugIns_PlugIn_ObjectPropertiesPages">ObjectPropertiesPages</a></td><td>
Override this function is you want to extend the object properties dialog</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_PlugIns_PlugIn_OnLoad">OnLoad</a></td><td>
Is called when the plug-in is being loaded.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_PlugIns_PlugIn_OnShutdown">OnShutdown</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_PlugIns_PlugIn_OptionsDialogPages">OptionsDialogPages</a></td><td>
Override this function if you want to extend the options dialog. This function is called whenever the user brings up the Options dialog.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_PlugIn_PathFromId">PathFromId</a></td><td>
Gets the path to an installed plug-in given the id of that plug-in</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_PlugIn_PathFromName">PathFromName</a></td><td>
Gets the path to an installed plug-in given the name of that plug-in</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_PlugIn_PlugInExists">PlugInExists</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_PlugIns_PlugIn_ReadDocument">ReadDocument</a></td><td>
Called whenever a Rhino document is being loaded and plug-in user data was encountered written by a plug-in with this plug-in's GUID.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_PlugIns_PlugIn_RegisterCommand">RegisterCommand</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_PlugIns_PlugIn_ReturnLicense">ReturnLicense</a></td><td>
Returns, or releases, a product license that was obtained from the Rhino licensing system. Note, most plug-ins do not need to call this as the Rhino licensing system will return all licenses when Rhino shuts down.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_PlugIns_PlugIn_SetLoadProtection">SetLoadProtection</a></td><td>
Set load protection state for a certain plug-in</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_PlugIns_PlugIn_ShouldCallWriteDocument">ShouldCallWriteDocument</a></td><td>
Called whenever a Rhino is about to save a .3dm file. If you want to save plug-in document data when a model is saved in a version 5 .3dm file, then you must override this function to return true and you must override WriteDocument().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_PlugIns_PlugIn_WriteDocument">WriteDocument</a></td><td>
Called when Rhino is saving a .3dm file to allow the plug-in to save document user data.</td></tr></table>&nbsp;
<a href="#plugin-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />