# ObjRef Properties
 

The <a href="T_Rhino_DocObjects_ObjRef">ObjRef</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ObjRef_GeometryComponentIndex">GeometryComponentIndex</a></td><td>
Gets the component index of the referenced (sub) geometry. Some objects have subobjects that are valid pieces of geometry. For example, breps have edges and faces that are valid curves and surfaces. Each subobject has a component index that is > 0. The parent geometry has a component index = -1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ObjRef_ObjectId">ObjectId</a></td><td>
Returns the id of the referenced Rhino object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ObjRef_RuntimeSerialNumber">RuntimeSerialNumber</a></td><td>
If > 0, then this is the value of a Rhino object's serial number field. The serial number is used instead of the pointer to prevent crashes in cases when the RhinoObject is deleted but an ObjRef continues to reference the Rhino object. The value of RuntimeSerialNumber is not saved in archives because it generally changes if you save and reload an archive.</td></tr></table>&nbsp;
<a href="#objref-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ObjRef">ObjRef Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />