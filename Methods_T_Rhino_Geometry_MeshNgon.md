# MeshNgon Methods
 

The <a href="T_Rhino_Geometry_MeshNgon">MeshNgon</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshNgon_BoundaryVertexIndexList">BoundaryVertexIndexList</a></td><td>
Get the ngon's outer boundary mesh vertex list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshNgon_CompareTo">CompareTo</a></td><td>
Compares this <a href="T_Rhino_Geometry_MeshNgon">MeshNgon</a> with otherNgon and returns a value of 1, 0, or -1. 
Priority is for vertex count, then face count, then vertex index list values, then face index list values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_MeshNgon_Create">Create</a></td><td>
Constructs an ngon from lists of mesh vertex and face indexes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshNgon_Equals_1">Equals(Object)</a></td><td>
Determines if otherObj is a MeshNgon and is identical to this ngon.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshNgon_Equals">Equals(MeshNgon)</a></td><td>
Determines if this ngon and otherNgon are identical.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshNgon_FaceIndexList">FaceIndexList</a></td><td>
Get the ngon's mesh face index list.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshNgon_GetHashCode">GetHashCode</a></td><td>
Returns a runtime-stable hashcode for the current mesh ngon. You are not allowed to rely on persistance of this hashcode in serialization, but for each instance of the application, this hashcode will be the same for ngons with identical vertex and face lists.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshNgon_Set">Set</a></td><td>
Set the ngon vertex and face index lists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshNgon_ToString">ToString</a></td><td>
Returns a string representation for this <a href="T_Rhino_Geometry_MeshNgon">MeshNgon</a>. This is to provide a meaningful visualization of this structure and is subject to change in newer releases.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#meshngon-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_MeshNgon">MeshNgon Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />