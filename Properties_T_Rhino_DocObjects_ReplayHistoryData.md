# ReplayHistoryData Properties
 

The <a href="T_Rhino_DocObjects_ReplayHistoryData">ReplayHistoryData</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ReplayHistoryData_Document">Document</a></td><td>
The document this record belongs to</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ReplayHistoryData_HistoryVersion">HistoryVersion</a></td><td>
ReplayHistory overrides check the version number to ensure the information saved in the history record is compatible with the current implementation of ReplayHistory</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ReplayHistoryData_RecordId">RecordId</a></td><td>
Each history record has a unique id that Rhino assigns when it adds the history record to the history record table</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ReplayHistoryData_Results">Results</a></td><td>
Provides access to BOTH inputs and outputs of the replay history operation. 
Use this property to then call an appropriate UpdateToX() method and make your custom history support work.</td></tr></table>&nbsp;
<a href="#replayhistorydata-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ReplayHistoryData">ReplayHistoryData Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />