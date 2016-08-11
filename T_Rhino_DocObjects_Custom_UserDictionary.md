# UserDictionary Class
 

Defines the storage data class for a <a href="T_Rhino_Collections_ArchivableDictionary">user dictionary</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Rhino_DocObjects_Custom_UserData">Rhino.DocObjects.Custom.UserData</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Rhino.DocObjects.Custom.UserDictionary<br />
**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class UserDictionary : UserData
```

**VB**<br />
``` VB
Public Class UserDictionary
	Inherits UserData
```

The UserDictionary type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Custom_UserDictionary__ctor">UserDictionary</a></td><td>
Initializes a new instance of the UserDictionary class</td></tr></table>&nbsp;
<a href="#userdictionary-class">Back to Top</a>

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
<a href="#userdictionary-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Custom_UserData_Dispose">Dispose()</a></td><td>
Actively reclaims unmanaged resources that this instance uses.
 (Inherited from <a href="T_Rhino_DocObjects_Custom_UserData">UserData</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_Custom_UserData_Dispose_1">Dispose(Boolean)</a></td><td>
For derived class implementers. 
This method is called with argument true when class user calls Dispose(), while with argument false when the Garbage Collector invokes the finalizer, or Finalize() method.

You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.

Also, you must call the base virtual method within your overriding method.

 (Inherited from <a href="T_Rhino_DocObjects_Custom_UserData">UserData</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_Custom_UserData_Finalize">Finalize</a></td><td>
Passively reclaims unmanaged resources when the class user did not explicitly call Dispose().
 (Inherited from <a href="T_Rhino_DocObjects_Custom_UserData">UserData</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_Custom_UserDictionary_OnDuplicate">OnDuplicate</a></td><td>
Clones the user data.
 (Overrides <a href="M_Rhino_DocObjects_Custom_UserData_OnDuplicate">UserData.OnDuplicate(UserData)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_Custom_UserData_OnTransform">OnTransform</a></td><td>
Is called when the object associated with this data is transformed. If you override this function, make sure to call the base class if you want the stored Transform to be updated.
 (Inherited from <a href="T_Rhino_DocObjects_Custom_UserData">UserData</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_Custom_UserDictionary_Read">Read</a></td><td>
Is called to read this entity.
 (Overrides <a href="M_Rhino_DocObjects_Custom_UserData_Read">UserData.Read(BinaryArchiveReader)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_Custom_UserDictionary_Write">Write</a></td><td>
Is called to write this entity.
 (Overrides <a href="M_Rhino_DocObjects_Custom_UserData_Write">UserData.Write(BinaryArchiveWriter)</a>.)</td></tr></table>&nbsp;
<a href="#userdictionary-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom Namespace</a><br />