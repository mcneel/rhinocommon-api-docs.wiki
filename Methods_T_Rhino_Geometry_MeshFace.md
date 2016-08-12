# MeshFace Methods
 

The <a href="T_Rhino_Geometry_MeshFace">MeshFace</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_CompareTo">CompareTo</a></td><td>
Compares this <a href="T_Rhino_Geometry_MeshFace">MeshFace</a> with another <a href="T_Rhino_Geometry_MeshFace">MeshFace</a> and returns a value of 1, 0, or -1, referring to dictionary order. 
Index evaluation priority is first A, then B, then C, then D.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">Equals(Object)</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_Equals_1">Equals(Object)</a></td><td>
Returns a value indicating whether the other object obj has precisely the same value as the current one.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_Equals">Equals(MeshFace)</a></td><td>
Returns a value indicating whether the other mesh face has precisely the same value as the current one.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_Flip">Flip</a></td><td>
Reverses the orientation of the face by swapping corners. The first corner is always maintained.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">GetHashCode()</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_GetHashCode">GetHashCode()</a></td><td>
Returns a runtime-stable hashcode for the current mesh face. You are not allowed to rely on persistance of this hashcode in serialization, but for each version of RhinoCommon, this hashcode will be the same for each mesh face.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_IsValid">IsValid()</a></td><td>
Gets a value indicating whether or not this mesh face is considered to be valid. Note that even valid mesh faces could potentially be invalid in the context of a specific Mesh, if one or more of the corner indices exceeds the number of vertices on the mesh. If you want to perform a complete validity check, use IsValid(int) instead.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_IsValid_2">IsValid(Int32)</a></td><td>
Gets a value indicating whether or not this mesh face is considered to be valid. Unlike the simple IsValid function, this function takes upper bound indices into account.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_IsValid_1">IsValid(Point3d[])</a></td><td>
Gets a value indicating whether or not this mesh face is considered to be valid. Unlike the simple IsValid function, this function takes actual point locations into account.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_Repair">Repair</a></td><td>
Attempts to repair this mesh face by taking both face indexes and actual vertex locations into account.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_Set">Set(Int32, Int32, Int32)</a></td><td>
Sets all the corners for this face as a triangle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_Set_1">Set(Int32, Int32, Int32, Int32)</a></td><td>
Sets all the corners for this face as a quad.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ToString()</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_MeshFace_ToString">ToString()</a></td><td>
Returns a string representation for this <a href="T_Rhino_Geometry_MeshFace">MeshFace</a>. This is to provide a meaningful visualization of this structure and is subject to change in newer releases.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#meshface-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_MeshFace">MeshFace Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />