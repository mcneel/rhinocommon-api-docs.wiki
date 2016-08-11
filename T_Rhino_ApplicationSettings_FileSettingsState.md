# FileSettingsState Class
 

Represents a snapshot of <a href="T_Rhino_ApplicationSettings_FileSettings">FileSettings</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.ApplicationSettings.FileSettingsState<br />
**Namespace:**&nbsp;<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class FileSettingsState
```

**VB**<br />
``` VB
Public Class FileSettingsState
```

The FileSettingsState type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_FileSettingsState_AutoSaveEnabled">AutoSaveEnabled</a></td><td>
Enables or disables Rhino's automatic file saving mechanism.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_FileSettingsState_AutoSaveInterval">AutoSaveInterval</a></td><td>
How often the document will be saved when Rhino's automatic file saving mechanism is enabled.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_FileSettingsState_AutoSaveMeshes">AutoSaveMeshes</a></td><td>
Saves render and display meshes in autosave file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_FileSettingsState_ClipboardCopyToPreviousRhinoVersion">ClipboardCopyToPreviousRhinoVersion</a></td><td>
Gets or sets a value that decides if copies to the clipboard are performed in both the current and previous Rhino clipboard formats. This means you will double the size of what is saved in the clipboard but will be able to copy from the current to the previous version using the clipboard.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_FileSettingsState_ClipboardOnExit">ClipboardOnExit</a></td><td>
Gets or sets a value that determines what to do with clipboad data on exit.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_FileSettingsState_CreateBackupFiles">CreateBackupFiles</a></td><td>
Gets or sets a value indicating whether to create backup files.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_FileSettingsState_FileLockingEnabled">FileLockingEnabled</a></td><td>
Ensures that only one person at a time can have a file open for saving.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_FileSettingsState_FileLockingOpenWarning">FileLockingOpenWarning</a></td><td>
Displays an information dialog which identifies computer file is open on.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_FileSettingsState_SaveViewChanges">SaveViewChanges</a></td><td>
true for users who consider view changes a document change.</td></tr></table>&nbsp;
<a href="#filesettingsstate-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#filesettingsstate-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings Namespace</a><br />