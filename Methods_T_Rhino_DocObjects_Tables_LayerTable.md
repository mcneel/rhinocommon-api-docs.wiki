# LayerTable Methods
 

The <a href="T_Rhino_DocObjects_Tables_LayerTable">LayerTable</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LayerTable_Add">Add()</a></td><td>
Adds a new layer with default definition to the layer table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_DocObjects_Tables_LayerTable_Add_1">Add(Layer)</a></td><td>
Adds a new layer with specified definition to the layer table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_DocObjects_Tables_LayerTable_Add_2">Add(String, Color)</a></td><td>
Adds a new layer with specified definition to the layer table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LayerTable_AddReferenceLayer">AddReferenceLayer()</a></td><td>
Adds a new reference layer with default definition to the layer table. Reference layers are not saved in files.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LayerTable_AddReferenceLayer_1">AddReferenceLayer(Layer)</a></td><td>
Adds a new reference layer with specified definition to the layer table Reference layers are not saved in files.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LayerTable_Delete">Delete</a></td><td>
Deletes layer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LayerTable_Find">Find(Guid, Boolean)</a></td><td>
Finds a layer with a matching ID.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_DocObjects_Tables_LayerTable_Find_1">Find(String, Boolean)</a></td><td>
Finds the layer with a given name. If multiple layers exist that have the same name, the first match layer index will be returned. 
Deleted layers have no name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LayerTable_FindByFullPath">FindByFullPath</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LayerTable_FindNext">FindNext</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LayerTable_ForceLayerVisible">ForceLayerVisible(Guid)</a></td><td>
Makes a layer and all of its parent layers visible.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LayerTable_ForceLayerVisible_1">ForceLayerVisible(Int32)</a></td><td>
Makes a layer and all of its parent layers visible.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LayerTable_GetEnumerator">GetEnumerator</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_DocObjects_Tables_LayerTable_GetUnusedLayerName">GetUnusedLayerName</a></td><td>
Gets the next unused layer name used as default when creating new layers.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LayerTable_Modify">Modify</a></td><td>
Modifies layer settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LayerTable_Purge">Purge</a></td><td>
Deletes a layer and all geometry objects on a layer</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LayerTable_SetCurrentLayerIndex">SetCurrentLayerIndex</a></td><td>
At all times, there is a "current" layer. Unless otherwise specified, new objects are assigned to the current layer. The current layer is never locked, hidden, or deleted.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LayerTable_Undelete">Undelete</a></td><td>
Undeletes a layer that has been deleted by DeleteLayer().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LayerTable_UndoModify">UndoModify(Int32)</a></td><td>
Restores the layer to its previous state, if the layer has been modified and the modification can be undone.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_LayerTable_UndoModify_1">UndoModify(Int32, UInt32)</a></td><td>
Restores the layer to its previous state, if the layer has been modified and the modification can be undone.</td></tr></table>&nbsp;
<a href="#layertable-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_LayerTable">LayerTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />