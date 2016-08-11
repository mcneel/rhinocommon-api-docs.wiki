# InstanceDefinitionTable Class
 

\[Missing <summary> documentation for "T:Rhino.DocObjects.Tables.InstanceDefinitionTable"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.DocObjects.Tables.InstanceDefinitionTable<br />
**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public sealed class InstanceDefinitionTable : IEnumerable<InstanceDefinition>, 
	IEnumerable
```

**VB**<br />
``` VB
Public NotInheritable Class InstanceDefinitionTable
	Implements IEnumerable(Of InstanceDefinition), IEnumerable
```

The InstanceDefinitionTable type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_InstanceDefinitionTable_ActiveCount">ActiveCount</a></td><td>
Number of items in the instance definitions table, excluding deleted definitions.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_InstanceDefinitionTable_Count">Count</a></td><td>
Number of items in the instance definitions table.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_InstanceDefinitionTable_Document">Document</a></td><td>
Document that owns this table.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_InstanceDefinitionTable_Item">Item</a></td><td>
Conceptually, the InstanceDefinition table is an array of Instance definitions. The operator[] can be used to get individual instance definition. An instance definition is either active or deleted and this state is reported by IsDeleted or will be null if it has been purged from the document.</td></tr></table>&nbsp;
<a href="#instancedefinitiontable-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_Add_1">Add(String, String, Point3d, IEnumerable(GeometryBase))</a></td><td>
Adds an instance definition to the instance definition table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_Add">Add(String, String, Point3d, GeometryBase, ObjectAttributes)</a></td><td>
Adds an instance definition to the instance definition table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_Add_2">Add(String, String, Point3d, IEnumerable(GeometryBase), IEnumerable(ObjectAttributes))</a></td><td>
Adds an instance definition to the instance definition table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_Compact">Compact</a></td><td>
Purge deleted instance definition information that is not in use. This function is time consuming and should be used in a thoughtful manner.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_Delete">Delete</a></td><td>
Deletes the instance definition.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_DestroySourceArchive">DestroySourceArchive</a></td><td>
Destroys all source archive information. Specifically: * <a href="P_Rhino_DocObjects_InstanceDefinition_SourceArchive">SourceArchive</a> is set to the empty string. * SourceRelativePath is set to false * The alternative source archive path is set to the empty string. * Checksum.Zero() is used to private destroy all checksum information. * <a href="P_Rhino_DocObjects_InstanceDefinition_UpdateType">UpdateType</a> is set to <a href="T_Rhino_DocObjects_InstanceDefinitionUpdateType">Static</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_Find">Find(Guid, Boolean)</a></td><td>
Finds the instance definition with a given id.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_Find_1">Find(String, Boolean)</a></td><td>
Finds the instance definition with a given name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_GetEnumerator">GetEnumerator</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_GetList">GetList</a></td><td>
Gets an array of instance definitions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_GetUnusedInstanceDefinitionName">GetUnusedInstanceDefinitionName()</a></td><td>
Gets unsed instance definition name used as default when creating new instance definitions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_GetUnusedInstanceDefinitionName_1">GetUnusedInstanceDefinitionName(String)</a></td><td>
Gets unsed instance definition name used as default when creating new instance definitions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_GetUnusedInstanceDefinitionName_2">GetUnusedInstanceDefinitionName(String, UInt32)</a></td><td>
Gets unsed instance definition name used as default when creating new instance definitions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_MakeSourcePathRelative">MakeSourcePathRelative</a></td><td>
Obsolete method that always returns false. Marks the source path for a linked instance definition as relative or absolute.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_Modify_1">Modify(Int32, String, String, Boolean)</a></td><td>
Modifies the instance definition name and description. Does not change instance definition ID or geometry.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_Modify">Modify(InstanceDefinition, String, String, Boolean)</a></td><td>
Modifies the instance definition name and description. Does not change instance definition ID or geometry.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_ModifyGeometry_1">ModifyGeometry(Int32, IEnumerable(GeometryBase))</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_ModifyGeometry">ModifyGeometry(Int32, GeometryBase, ObjectAttributes)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_ModifyGeometry_2">ModifyGeometry(Int32, IEnumerable(GeometryBase), IEnumerable(ObjectAttributes))</a></td><td>
Modifies the instance definition geometry and replaces all references to the current definition with references to the new definition.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_ModifySourceArchive">ModifySourceArchive</a></td><td>
If the instance definition is linked or embedded, use SetSource to specify the source archive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_Purge">Purge</a></td><td>
Purges an instance definition and its definition geometry.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_RefreshLinkedBlock">RefreshLinkedBlock</a></td><td>
Reload linked block definitions and update the Rhino display.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_Undelete">Undelete</a></td><td>
Undeletes an instance definition that has been deleted by Delete()</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_UndoModify">UndoModify</a></td><td>
Restores the instance definition to its previous state, if the instance definition has been modified and the modification can be undone.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Tables_InstanceDefinitionTable_UpdateLinkedInstanceDefinition">UpdateLinkedInstanceDefinition</a></td><td>
Read the objects from a file and use them as the instance's definition geometry.</td></tr></table>&nbsp;
<a href="#instancedefinitiontable-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />