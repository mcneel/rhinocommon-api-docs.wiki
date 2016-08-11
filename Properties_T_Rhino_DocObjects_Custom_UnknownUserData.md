# UnknownUserData Properties
 

The <a href="T_Rhino_DocObjects_Custom_UnknownUserData">UnknownUserData</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_UserData_Description">Description</a></td><td>
Descriptive name of the user data.
 (Inherited from <a href="T_Rhino_DocObjects_Custom_UserData">UserData</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_UserData_ShouldWrite">ShouldWrite</a></td><td>
If you want to save this user data in a 3dm file, override ShouldWrite and return true. If you do support serialization, you must also override the Read and Write functions.
 (Inherited from <a href="T_Rhino_DocObjects_Custom_UserData">UserData</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_UserData_Transform">Transform</a></td><td>
Updated if user data is attached to a piece of geometry that is transformed and the virtual OnTransform() is not overridden. If you override OnTransform() and want Transform to be updated, then call the base class OnTransform() in your override. The default constructor sets Transform to the identity.
 (Inherited from <a href="T_Rhino_DocObjects_Custom_UserData">UserData</a>.)</td></tr></table>&nbsp;
<a href="#unknownuserdata-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Custom_UnknownUserData">UnknownUserData Class</a><br /><a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom Namespace</a><br />