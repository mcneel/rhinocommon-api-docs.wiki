# LinetypeTable Class
 

\[Missing <summary> documentation for "T:Rhino.DocObjects.Tables.LinetypeTable"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.DocObjects.Tables.LinetypeTable<br />
**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public sealed class LinetypeTable : IEnumerable<Linetype>, 
	IEnumerable
```

**VB**<br />
``` VB
Public NotInheritable Class LinetypeTable
	Implements IEnumerable(Of Linetype), IEnumerable
```

The LinetypeTable type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_LinetypeTable_ActiveCount">ActiveCount</a></td><td>
Returns number of linetypes in the linetypes table, excluding deleted linetypes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_LinetypeTable_ByLayerLinetypeName">ByLayerLinetypeName</a></td><td>
Returns the text name of the bylayer linetype.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_LinetypeTable_ContinuousLinetypeName">ContinuousLinetypeName</a></td><td>
Returns the text name of the continuous linetype.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_LinetypeTable_Count">Count</a></td><td>
Returns number of linetypes in the linetypes table, including deleted linetypes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_LinetypeTable_CurrentLinetype">CurrentLinetype</a></td><td>
Returns reference to the current linetype. Note that this reference may become invalid after a call to AddLinetype().</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_LinetypeTable_CurrentLinetypeIndex">CurrentLinetypeIndex</a></td><td>
At all times, there is a "current" linetype. Unless otherwise specified, new objects are assigned to the current linetype. If the current linetype source is LinetypeFromLayer the object's layer's linetype is used instead.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_LinetypeTable_CurrentLinetypeSource">CurrentLinetypeSource</a></td><td>
Source used by an object to determine its current linetype to be used by new objects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_LinetypeTable_Document">Document</a></td><td>
Document that owns this table.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_LinetypeTable_Item">Item</a></td><td>
Conceptually, the linetype table is an array of linetypes. The operator[] can be used to get individual linetypes. A linetype is either active or deleted and this state is reported by Linetype.IsDeleted.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_LinetypeTable_LinetypeScale">LinetypeScale</a></td><td>
For display in Rhino viewports, the linetypes are scaled by a single scale factor for all viewports. This is not used for printing, where all linetype patterns are scaled to print in their defined size 1:1 on the paper.</td></tr></table>&nbsp;
<a href="#linetypetable-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LinetypeTable_Add">Add(Linetype)</a></td><td>
Adds a new linetype with specified definition to the linetype table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LinetypeTable_Add_1">Add(String, IEnumerable(Double))</a></td><td>
Adds a new linetype with specified definition to the linetype table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LinetypeTable_AddReferenceLinetype">AddReferenceLinetype</a></td><td>
Adds a reference linetypes that will not be saved in files.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LinetypeTable_Delete">Delete(IEnumerable(Int32), Boolean)</a></td><td>
Deletes multiple linetypes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LinetypeTable_Delete_1">Delete(Int32, Boolean)</a></td><td>
Deletes linetype.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LinetypeTable_Find">Find(Guid, Boolean)</a></td><td>
Finds a linetype with a matching ID.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LinetypeTable_Find_1">Find(String, Boolean)</a></td><td>
Obsolete. Use the other overload.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LinetypeTable_GetEnumerator">GetEnumerator</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LinetypeTable_GetUnusedLinetypeName">GetUnusedLinetypeName</a></td><td>
Obsolete. Use the other overload. Gets unused linetype name used as default when creating new linetypes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LinetypeTable_LinetypeIndexForObject">LinetypeIndexForObject</a></td><td>
Returns the effective linetype index to be used to find the linetype definition to draw an object. If an object's linetype source is LinetypeFromObject, the linetype index in the object's attributes is used. If an object's linetype source is LinetypeFromLayer the linetype index from the object's layer is used.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LinetypeTable_Modify">Modify</a></td><td>
Modify linetype settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LinetypeTable_SetCurrentLinetypeIndex">SetCurrentLinetypeIndex</a></td><td>
At all times, there is a "current" linetype. Unless otherwise specified, new objects are assigned to the current linetype. The current linetype is never deleted.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LinetypeTable_Undelete">Undelete</a></td><td>
Restores a linetype that has been deleted.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LinetypeTable_UndoModify">UndoModify</a></td><td>
If the linetype has been modified and the modifcation can be undone, then UndoModify() will restore the linetype to its previous state.</td></tr></table>&nbsp;
<a href="#linetypetable-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />