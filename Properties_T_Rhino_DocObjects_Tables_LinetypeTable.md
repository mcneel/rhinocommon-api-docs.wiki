# LinetypeTable Properties
 

The <a href="T_Rhino_DocObjects_Tables_LinetypeTable">LinetypeTable</a> type exposes the following members.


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
<a href="#linetypetable-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_LinetypeTable">LinetypeTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />