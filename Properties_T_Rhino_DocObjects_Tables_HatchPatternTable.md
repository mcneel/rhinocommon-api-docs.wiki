# HatchPatternTable Properties
 

The <a href="T_Rhino_DocObjects_Tables_HatchPatternTable">HatchPatternTable</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_HatchPatternTable_Count">Count</a></td><td>
Number of patterns in the table.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_DocObjects_Tables_HatchPatternTable_CurrentHatchPatternIndex">CurrentHatchPatternIndex</a></td><td>
At all times, there is a "current" hatch pattern. Unless otherwise specified, new objects are assigned to the current hatch pattern. The current hatch pattern is never locked, hidden, or deleted.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_HatchPatternTable_Document">Document</a></td><td>
Document that owns this table.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Tables_HatchPatternTable_Item">Item</a></td><td>
Conceptually, the hatch pattern table is an array of hatch patterns. The operator[] can be used to get individual hatch patterns. A hatch pattern is either active or deleted and this state is reported by HatchPattern.IsDeleted.</td></tr></table>&nbsp;
<a href="#hatchpatterntable-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_HatchPatternTable">HatchPatternTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />