# Mesh Properties
 

The <a href="T_Rhino_Geometry_Mesh">Mesh</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Mesh_ComponentStates">ComponentStates</a></td><td>
Gets access to the vertex hidden/visibility collection in this mesh. This is a runtime property and it is not saved in the 3dm file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Mesh_DisjointMeshCount">DisjointMeshCount</a></td><td>
Gets the number of disjoint (topologically unconnected) pieces in this mesh.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Mesh_FaceNormals">FaceNormals</a></td><td>
Gets access to the face normal collection in this mesh.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Geometry_Mesh_Faces">Faces</a></td><td>
Gets access to the mesh face list.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_HasBrepForm">HasBrepForm</a></td><td>
Returns true if the Brep.TryConvertBrep function will be successful for this object
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Mesh_HasCachedTextureCoordinates">HasCachedTextureCoordinates</a></td><td>
Will return true if SetCachedTextureCoordinates has been called; otherwise will return false.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_HasUserData">HasUserData</a></td><td>
Gets true if this class has any custom information attached to it through UserData.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Mesh_IsClosed">IsClosed</a></td><td>
Gets a value indicating whether a mesh is considered to be closed (solid). A mesh is considered solid when every mesh edge borders two or more faces.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_IsDeformable">IsDeformable</a></td><td>
true if object can be accurately modified with "squishy" transformations like projections, shears, and non-uniform scaling.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_IsDocumentControlled">IsDocumentControlled</a></td><td>
If true this object may not be modified. Any properties or functions that attempt to modify this object when it is set to "IsReadOnly" will throw a NotSupportedException.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_IsValid">IsValid</a></td><td>
Tests an object to see if it is valid.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Mesh_Ngons">Ngons</a></td><td>
Gets access to the mesh ngon list. 
Ngons represent groups of Faces (triangles + quads).

Faces are used to tessellate an Ngon internally.

When a triangle or quad is referenced in the Ngon list, it is no longer visualized and conceived as a single entity, but takes part of the Ngon.

If you need to get access to both Ngons and the faces that are not referenced by Ngons, that is, all polygons that are visible in the mesh, then use the <a href="M_Rhino_Geometry_Mesh_GetNgonAndFacesEnumerable">GetNgonAndFacesEnumerable()</a> helper method.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Geometry_Mesh_Normals">Normals</a></td><td>
Gets access to the vertex normal collection in this mesh.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_ObjectType">ObjectType</a></td><td>
Useful for switch statements that need to differentiate between basic object types like points, curves, surfaces, and so on.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Mesh_PartitionCount">PartitionCount</a></td><td>
Number of partition information chunks stored on this mesh based on the last call to CreatePartitions</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Mesh_TextureCoordinates">TextureCoordinates</a></td><td>
Gets access to the vertex texture coordinate collection in this mesh.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Mesh_TopologyEdges">TopologyEdges</a></td><td>
Gets the <a href="T_Rhino_Geometry_Collections_MeshTopologyEdgeList">MeshTopologyEdgeList</a> object associated with this mesh. 
This object stores edge connectivity.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Mesh_TopologyVertices">TopologyVertices</a></td><td>
Gets the <a href="T_Rhino_Geometry_Collections_MeshTopologyVertexList">MeshTopologyVertexList</a> object associated with this mesh. 
This object stores vertex connectivity and the indices of vertices that were unified while computing the edge topology.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_UserData">UserData</a></td><td>
List of custom information that is attached to this class.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Runtime_CommonObject_UserDictionary">UserDictionary</a></td><td>
Dictionary of custom information attached to this class. The dictionary is actually user data provided as an easy to use sharable set of information.
 (Inherited from <a href="T_Rhino_Runtime_CommonObject">CommonObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_GeometryBase_UserStringCount">UserStringCount</a></td><td>
Gets the amount of user strings.
 (Inherited from <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Mesh_VertexColors">VertexColors</a></td><td>
Gets access to the (optional) vertex color collection in this mesh.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Geometry_Mesh_Vertices">Vertices</a></td><td>
Gets access to the vertices set of this mesh.</td></tr></table>&nbsp;
<a href="#mesh-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />