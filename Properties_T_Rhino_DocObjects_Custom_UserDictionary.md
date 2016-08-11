# UserDictionary Properties
 

The <a href="T_Rhino_DocObjects_Custom_UserDictionary">UserDictionary</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_UserDictionary_Description">Description</a></td><td>
Gets the text "RhinoCommon UserDictionary".
 (Overrides <a href="P_Rhino_DocObjects_Custom_UserData_Description">UserData.Description</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_UserDictionary_Dictionary">Dictionary</a></td><td>
Gets the dictionary that is associated with this class. 
This dictionary is unique.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_UserDictionary_ShouldWrite">ShouldWrite</a></td><td>
Writes this entity if the count is larger than 0.
 (Overrides <a href="P_Rhino_DocObjects_Custom_UserData_ShouldWrite">UserData.ShouldWrite</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_UserData_Transform">Transform</a></td><td>
Updated if user data is attached to a piece of geometry that is transformed and the virtual OnTransform() is not overridden. If you override OnTransform() and want Transform to be updated, then call the base class OnTransform() in your override. The default constructor sets Transform to the identity.
 (Inherited from <a href="T_Rhino_DocObjects_Custom_UserData">UserData</a>.)</td></tr></table>&nbsp;
<a href="#userdictionary-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Custom_UserDictionary">UserDictionary Class</a><br /><a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom Namespace</a><br />