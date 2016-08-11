# MeshPoint Properties
 

The <a href="T_Rhino_Geometry_MeshPoint">MeshPoint</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshPoint_ComponentIndex">ComponentIndex</a></td><td>
Gets the component index of the intersecting element in the mesh.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshPoint_EdgeIndex">EdgeIndex</a></td><td>
When set, EdgeIndex is an index of an edge in the mesh's edge list.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshPoint_EdgeParameter">EdgeParameter</a></td><td>
Edge parameter when found.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshPoint_FaceIndex">FaceIndex</a></td><td>
FaceIndex is an index of a face in mesh.Faces. When ComponentIndex refers to a vertex, any face that uses the vertex may appear as FaceIndex. When ComponenctIndex refers to an Edge or EdgeIndex is set, then any face that uses that edge may appear as FaceIndex.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshPoint_Mesh">Mesh</a></td><td>
The mesh that is ralated to this point.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshPoint_Point">Point</a></td><td>
Gets the location (position) of this point.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshPoint_T">T</a></td><td>
Barycentric quad coordinates for the point on the mesh face mesh.Faces[FaceIndex]. If the face is a triangle disregard T[3] (it should be set to 0.0). If the face is a quad and is split between vertexes 0 and 2, then T[3] will be 0.0 when point is on the triangle defined by vi[0], vi[1], vi[2], and T[1] will be 0.0 when point is on the triangle defined by vi[0], vi[2], vi[3]. If the face is a quad and is split between vertexes 1 and 3, then T[2] will be 0.0 when point is on the triangle defined by vi[0], vi[1], vi[3], and m_t[0] will be 0.0 when point is on the triangle defined by vi[1], vi[2], vi[3].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshPoint_Triangle">Triangle</a></td><td>
Face triangle where the intersection takes place: 
0 is unset

A is 0,1,2

B is 0,2,3

C is 0,1,3

D is 1,2,3</td></tr></table>&nbsp;
<a href="#meshpoint-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_MeshPoint">MeshPoint Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />