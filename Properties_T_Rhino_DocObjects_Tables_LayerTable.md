# LayerTable Properties
 

The <a href="T_Rhino_DocObjects_Tables_LayerTable">LayerTable</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_LayerTable_ActiveCount">ActiveCount</a></td><td>
Returns number of layers in the layer table, excluding deleted layers.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_LayerTable_Count">Count</a></td><td>
Returns number of layers in the layer table, including deleted layers.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_DocObjects_Tables_LayerTable_CurrentLayer">CurrentLayer</a></td><td>
At all times, there is a "current" layer. Unless otherwise specified, new objects are assigned to the current layer. The current layer is never locked, hidden, or deleted. Returns reference to the current layer. Note that this reference may become invalid after a call to AddLayer().</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_DocObjects_Tables_LayerTable_CurrentLayerIndex">CurrentLayerIndex</a></td><td>
At all times, there is a "current" layer. Unless otherwise specified, new objects are assigned to the current layer. The current layer is never locked, hidden, or deleted. Resturns: Zero based layer table index of the current layer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_LayerTable_Document">Document</a></td><td>
Document that owns this table.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_LayerTable_Item">Item</a></td><td>
Conceptually, the layer table is an array of layers. The operator[] can be used to get individual layers. A layer is either active or deleted and this state is reported by Layer.IsDeleted.</td></tr></table>&nbsp;
<a href="#layertable-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_LayerTable">LayerTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />