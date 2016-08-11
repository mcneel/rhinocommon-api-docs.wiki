# FileSettings Class
 

Contains static methods and properties relating Rhino files.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.ApplicationSettings.FileSettings<br />
**Namespace:**&nbsp;<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static class FileSettings
```

**VB**<br />
``` VB
Public NotInheritable Class FileSettings
```

The FileSettings type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_FileSettings_AutoSaveEnabled">AutoSaveEnabled</a></td><td>
Enables or disables Rhino's automatic file saving mechanism.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_FileSettings_AutoSaveFile">AutoSaveFile</a></td><td>
the file name used by Rhino's automatic file saving mechanism.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_FileSettings_AutoSaveInterval">AutoSaveInterval</a></td><td>
how often the document will be saved when Rhino's automatic file saving mechanism is enabled.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_FileSettings_AutoSaveMeshes">AutoSaveMeshes</a></td><td>
save render and display meshes in autosave file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_FileSettings_ClipboardCopyToPreviousRhinoVersion">ClipboardCopyToPreviousRhinoVersion</a></td><td>
Gets or sets a value that decides if copies to the clipboard are performed in both the current and previous Rhino clipboard formats. This means you will double the size of what is saved in the clipboard but will be able to copy from the current to the previous version using the clipboard.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_FileSettings_ClipboardOnExit">ClipboardOnExit</a></td><td>
Gets or sets a value that determines what to do with clipboad data on exit.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_FileSettings_CreateBackupFiles">CreateBackupFiles</a></td><td>
Gets or sets a value that controls the creation of backup files.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_FileSettings_DefaultRuiFile">DefaultRuiFile</a></td><td>
Gets the path to the default RUI file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_FileSettings_ExecutableFolder">ExecutableFolder</a></td><td>
Returns the directory where the main Rhino executable is located.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_FileSettings_FileLockingEnabled">FileLockingEnabled</a></td><td>
Ensure that only one person at a time can have a file open for saving.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_FileSettings_FileLockingOpenWarning">FileLockingOpenWarning</a></td><td>
Gets or sets whether to display the information dialog which identifies computer files.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_FileSettings_HelpFilePath">HelpFilePath</a></td><td>
Gets the Rhino help file path.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_FileSettings_InstallFolder">InstallFolder</a></td><td>
Returns Rhino's installation folder.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_FileSettings_LocalProfileDataFolder">LocalProfileDataFolder</a></td><td>
Get full path to a Rhino specific sub-folder under the per-user Local (non-roaming) Profile folder. This is the folder where user-specific data is stored. On Windows 7, 8, usually someplace like: "C:\Users\[USERNAME]\AppData\Local\McNeel\Rhinoceros\[VERSION_NUMBER]\"</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_FileSettings_SaveViewChanges">SaveViewChanges</a></td><td>
true for users who consider view changes a document change.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_FileSettings_SearchPathCount">SearchPathCount</a></td><td>
Gets the amount of search paths that are currently defined.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_FileSettings_TemplateFile">TemplateFile</a></td><td>
Returns or sets the location of Rhino's template file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_FileSettings_TemplateFolder">TemplateFolder</a></td><td>
Returns or sets the location of Rhino's template files.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_FileSettings_WorkingFolder">WorkingFolder</a></td><td>
Returns or sets Rhino's working directory, or folder. The working folder is the default folder for all file operations.</td></tr></table>&nbsp;
<a href="#filesettings-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_FileSettings_AddSearchPath">AddSearchPath</a></td><td>
Adds a new imagePath to Rhino's search imagePath list. See "Options Files settings" in the Rhino help file for more details.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_FileSettings_AutoSaveBeforeCommands">AutoSaveBeforeCommands</a></td><td>
Input list of commands that force AutoSave prior to running.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_FileSettings_DeleteSearchPath">DeleteSearchPath</a></td><td>
Removes an existing imagePath from Rhino's search imagePath list. See "Options Files settings" in the Rhino help file for more details.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_FileSettings_FindFile">FindFile</a></td><td>
Searches for a file using Rhino's search imagePath. Rhino will look for a file in the following locations: 1. The current document's folder. 2. Folder's specified in Options dialog, File tab. 3. Rhino's System folders.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_FileSettings_GetCurrentState">GetCurrentState</a></td><td>
Returns the current state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_FileSettings_GetDataFolder">GetDataFolder</a></td><td>
Gets the data folder for machine or current user.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_FileSettings_GetDefaultState">GetDefaultState</a></td><td>
Returns the default state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_FileSettings_GetSearchPaths">GetSearchPaths</a></td><td>
Returns all of the imagePath items in Rhino's search imagePath list. See "Options Files settings" in the Rhino help file for more details.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_FileSettings_RecentlyOpenedFiles">RecentlyOpenedFiles</a></td><td>
Returns a list of recently opened files. Note that this function does not check to make sure that these files still exist.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_FileSettings_SetAutoSaveBeforeCommands">SetAutoSaveBeforeCommands</a></td><td>
Set list of commands that force AutoSave prior to running.</td></tr></table>&nbsp;
<a href="#filesettings-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings Namespace</a><br />