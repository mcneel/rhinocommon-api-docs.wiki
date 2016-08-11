# LinetypeTable Methods
 

The <a href="T_Rhino_DocObjects_Tables_LinetypeTable">LinetypeTable</a> type exposes the following members.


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
<a href="#linetypetable-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_LinetypeTable">LinetypeTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />