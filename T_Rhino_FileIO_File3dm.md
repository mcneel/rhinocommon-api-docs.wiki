# File3dm Class
 

Represents a 3dm file, which is stored using the OpenNURBS file standard. 
The 3dm format is the main Rhinoceros storage format.

Visit http://www.opennurbs.com/ for more details.



## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.FileIO.File3dm<br />
**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class File3dm : IDisposable
```

**VB**<br />
``` VB
Public Class File3dm
	Implements IDisposable
```

The File3dm type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dm__ctor">File3dm</a></td><td>
Initializes a new instance of a 3dm file.</td></tr></table>&nbsp;
<a href="#file3dm-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dm_ApplicationDetails">ApplicationDetails</a></td><td>
Gets or sets details for the application that wrote this file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dm_ApplicationName">ApplicationName</a></td><td>
Gets or sets the name of the application that wrote this file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dm_ApplicationUrl">ApplicationUrl</a></td><td>
Gets or sets a URL for the application that wrote this file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dm_Created">Created</a></td><td>
Get the DateTime that this file was originally created. If the value is not set in the 3dm file, then DateTime.MinValue is returned</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dm_CreatedBy">CreatedBy</a></td><td>
Gets a string that names the user who created the file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dm_DimStyles">DimStyles</a></td><td>
Dimension Styles in this file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dm_HatchPatterns">HatchPatterns</a></td><td>
Hatch patterns in this file</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dm_HistoryRecords">HistoryRecords</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dm_InstanceDefinitions">InstanceDefinitions</a></td><td>
Instance definitions in this file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dm_LastEdited">LastEdited</a></td><td>
Get the DateTime that this file was last edited. If the value is not set in the 3dm file, then DateTime.MinValue is returned</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dm_LastEditedBy">LastEditedBy</a></td><td>
Gets a string that names the user who last edited the file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dm_Layers">Layers</a></td><td>
Layers in this file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dm_Linetypes">Linetypes</a></td><td>
Linetypes in this file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dm_Materials">Materials</a></td><td>
Materials in this file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dm_NamedViews">NamedViews</a></td><td>
Named view list</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dm_Notes">Notes</a></td><td>
Gets or sets the model notes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dm_Objects">Objects</a></td><td>
Gets access to the <a href="T_Rhino_FileIO_File3dmObjectTable">File3dmObjectTable</a> class associated with this file, which contains all objects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dm_PlugInData">PlugInData</a></td><td>
Custom plug-in data in this file. This data is not attached to any geometry or attributes</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dm_Revision">Revision</a></td><td>
Gets or sets the revision number.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dm_Settings">Settings</a></td><td>
Settings include tolerance, and unit system, and defaults used for creating views and objects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dm_StartSectionComments">StartSectionComments</a></td><td>
Gets or sets the start section comments, which are the comments with which the 3dm file begins.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dm_Views">Views</a></td><td>
Views that represent the RhinoViews which are displayed when Rhino loads this file</td></tr></table>&nbsp;
<a href="#file3dm-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dm_Audit">Audit</a></td><td>
This function is only kept for forward assembly compatibility.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dm_Dispose">Dispose()</a></td><td>
Actively reclaims unmanaged resources that this instance uses.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_FileIO_File3dm_Dispose_1">Dispose(Boolean)</a></td><td>
For derived class implementers. 
This method is called with argument true when class user calls Dispose(), while with argument false when the Garbage Collector invokes the finalizer, or Finalize() method.

You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.

Also, you must call the base virtual method within your overriding method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dm_Dump">Dump</a></td><td>
Prepares a text dump of the entire model.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dm_DumpSummary">DumpSummary</a></td><td>
Prepares a text dump of model properties and settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dm_DumpToTextLog">DumpToTextLog</a></td><td>
Prepares a text dump of the entire model.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_FileIO_File3dm_Finalize">Finalize</a></td><td>
Passively reclaims unmanaged resources when the class user did not explicitly call Dispose().
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dm_IsValid_1">IsValid(String)</a></td><td>
The File3dm object is kept consistent during its creation. Therefore, this function now returns only true.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dm_IsValid">IsValid(TextLog)</a></td><td>
The File3dm object is kept consistent during its creation. Therefore, this function now returns only true.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dm_Polish">Polish</a></td><td>
This function is only kept for forward assembly compatibility.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_FileIO_File3dm_Read">Read(String)</a></td><td>
Reads a 3dm file from a specified location.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_FileIO_File3dm_Read_1">Read(String, File3dm.TableTypeFilter, File3dm.ObjectTypeFilter)</a></td><td>
Reads a 3dm file from a specified location.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_FileIO_File3dm_ReadApplicationData">ReadApplicationData</a></td><td>
Reads only the application information from an existing 3dm file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_FileIO_File3dm_ReadArchiveVersion">ReadArchiveVersion</a></td><td>
Reads only the archive 3dm version from an existing 3dm file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_FileIO_File3dm_ReadNotes">ReadNotes</a></td><td>
Reads only the notes from an existing 3dm file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_FileIO_File3dm_ReadPreviewImage">ReadPreviewImage</a></td><td>
Attempts to read the preview image out of a 3dm file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_FileIO_File3dm_ReadRevisionHistory">ReadRevisionHistory</a></td><td>
Quickly check a file for it's revision information. This function does not read the entire file, just what it needs to get revision information out</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_FileIO_File3dm_ReadWithLog_1">ReadWithLog(String, String)</a></td><td>
Read a 3dm file from a specified location and log any archive reading errors.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_FileIO_File3dm_ReadWithLog">ReadWithLog(String, File3dm.TableTypeFilter, File3dm.ObjectTypeFilter, String)</a></td><td>
Reads a 3dm file from a specified location.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dm_Write">Write(String, File3dmWriteOptions)</a></td><td>
Writes contents of this model to an openNURBS archive. If the model is not valid, then Write will refuse to write it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dm_Write_1">Write(String, Int32)</a></td><td>
Writes contents of this model to an openNURBS archive. If the model is not valid, then Write will refuse to write it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dm_WriteWithLog">WriteWithLog</a></td><td>
Writes contents of this model to an openNURBS archive. If the model is not valid, then Write will refuse to write it.</td></tr></table>&nbsp;
<a href="#file3dm-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />