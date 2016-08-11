# MaterialTable Properties
 

The <a href="T_Rhino_DocObjects_Tables_MaterialTable">MaterialTable</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_MaterialTable_Count">Count</a></td><td>
Returns number of materials in the material table, including deleted materials.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_MaterialTable_CurrentMaterialIndex">CurrentMaterialIndex</a></td><td>
At all times, there is a "current" material. Unless otherwise specified, new objects are assigned to the current material. The current material is never locked, hidden, or deleted.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_MaterialTable_CurrentMaterialSource">CurrentMaterialSource</a></td><td>
Gets or sets the current material source.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_MaterialTable_Document">Document</a></td><td>
Document that owns this table.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_MaterialTable_Item">Item</a></td><td>
Conceptually, the material table is an array of materials. The operator[] can be used to get individual materials. A material is either active or deleted and this state is reported by Material.IsDeleted.</td></tr></table>&nbsp;
<a href="#materialtable-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_MaterialTable">MaterialTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />