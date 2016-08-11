# InstanceDefinitionTable Properties
 

The <a href="T_Rhino_DocObjects_Tables_InstanceDefinitionTable">InstanceDefinitionTable</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_InstanceDefinitionTable_ActiveCount">ActiveCount</a></td><td>
Number of items in the instance definitions table, excluding deleted definitions.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_InstanceDefinitionTable_Count">Count</a></td><td>
Number of items in the instance definitions table.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_InstanceDefinitionTable_Document">Document</a></td><td>
Document that owns this table.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_InstanceDefinitionTable_Item">Item</a></td><td>
Conceptually, the InstanceDefinition table is an array of Instance definitions. The operator[] can be used to get individual instance definition. An instance definition is either active or deleted and this state is reported by IsDeleted or will be null if it has been purged from the document.</td></tr></table>&nbsp;
<a href="#instancedefinitiontable-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_InstanceDefinitionTable">InstanceDefinitionTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />