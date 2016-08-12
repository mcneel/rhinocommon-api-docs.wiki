# MeshFaceList Class
 

Provides access to the faces and Face related functionality of a Mesh.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Geometry.Collections.MeshFaceList<br />
**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public class MeshFaceList : IList<MeshFace>, 
	ICollection<MeshFace>, IEnumerable<MeshFace>, IEnumerable, 
	IList, ICollection, IReadOnlyList<MeshFace>, IReadOnlyCollection<MeshFace>
```

**VB**<br />
``` VB
Public Class MeshFaceList
	Implements IList(Of MeshFace), ICollection(Of MeshFace), 
	IEnumerable(Of MeshFace), IEnumerable, IList, ICollection, 
	IReadOnlyList(Of MeshFace), IReadOnlyCollection(Of MeshFace)
```

The MeshFaceList type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshFaceList_Capacity">Capacity</a></td><td>
Gets or sets the total number of mesh triangles and quads the internal data structure can hold without resizing.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshFaceList_Count">Count</a></td><td>
Gets or sets the number of mesh faces.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshFaceList_Item">Item</a></td><td>
Returns the mesh face at the given index.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshFaceList_QuadCount">QuadCount</a></td><td>
Gets the number of faces that are quads (4 corners).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshFaceList_TriangleCount">TriangleCount</a></td><td>
Gets the number of faces that are triangles (3 corners).</td></tr></table>&nbsp;
<a href="#meshfacelist-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_AddFace">AddFace(MeshFace)</a></td><td>
Appends a new mesh face to the end of the mesh face list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_AddFace_1">AddFace(Int32, Int32, Int32)</a></td><td>
Appends a new triangular face to the end of the mesh face list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_AddFace_2">AddFace(Int32, Int32, Int32, Int32)</a></td><td>
Appends a new quadragular face to the end of the mesh face list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_AddFaces">AddFaces</a></td><td>
Appends a list of faces to the end of the mesh face list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_AdjacentFaces">AdjacentFaces</a></td><td>
Gets all faces that share a topological edge with a given face.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_Clear">Clear</a></td><td>
Clears the Face list on the mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_ConvertNonPlanarQuadsToTriangles">ConvertNonPlanarQuadsToTriangles</a></td><td>
Splits non-planar quads into two triangles based on given params.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_ConvertQuadsToTriangles">ConvertQuadsToTriangles</a></td><td>
Splits all quads along the short diagonal.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_ConvertTrianglesToQuads">ConvertTrianglesToQuads</a></td><td>
Joins adjacent triangles into quads if the resulting quad is 'nice'.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_CullDegenerateFaces">CullDegenerateFaces</a></td><td>
Attempts to removes degenerate faces from the mesh. 
Degenerate faces are faces that contains such a combination of indices, that their final shape collapsed in a line or point.

Before returning, this method also attempts to repair faces by juggling vertex indices.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_DeleteFaces">DeleteFaces</a></td><td>
Removes a collection of faces from the mesh without affecting the remaining geometry.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_Destroy">Destroy</a></td><td>
Releases all memory allocated to store faces. The list capacity will be 0 after this call. 
Subsequent calls can add new items.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_GetConnectedFaces">GetConnectedFaces</a></td><td>
Find all connected face indices where adjacent face normals meet the criteria of angleRadians and greaterThanAngle</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_GetConnectedFacesToEdges">GetConnectedFacesToEdges</a></td><td>
Uses startFaceIndex and finds all connected face indexes up to unwelded or naked edges. If treatNonmanifoldLikeUnwelded is true then non-manifold edges will be considered as unwelded or naked</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_GetEnumerator">GetEnumerator</a></td><td>
Gets an enumerator that yields all faces in this collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_GetFace">GetFace</a></td><td>
Returns the mesh face at the given index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_GetFaceAspectRatio">GetFaceAspectRatio</a></td><td>
Returns the mesh face at the given index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_GetFaceBoundingBox">GetFaceBoundingBox</a></td><td>
Gets the bounding box of a face.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_GetFaceCenter">GetFaceCenter</a></td><td>
Gets the center point of a face. 
For a triangular face, this is the centroid or barycenter.

For a quad, this is the avarage of four coner points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_GetFaceVertices">GetFaceVertices</a></td><td>
Gets the 3D location of the vertices forming a face.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_GetTopologicalVertices">GetTopologicalVertices</a></td><td>
Gets the topology vertex indices of a face.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_HasNakedEdges">HasNakedEdges</a></td><td>
Returns true if at least one of the face edges are not topologically connected to any other faces.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_Insert">Insert</a></td><td>
Inserts a mesh face at a defined index in this list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_IsHidden">IsHidden</a></td><td>
Gets a value indicating whether a face is hidden. 
A face is hidden if, and only if, at least one of its vertices is hidden.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_RemoveAt">RemoveAt</a></td><td>
Removes a face from the mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_SetFace">SetFace(Int32, MeshFace)</a></td><td>
Sets a face at a specific index of the mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_SetFace_1">SetFace(Int32, Int32, Int32, Int32)</a></td><td>
Sets a triangular face at a specific index of the mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_SetFace_2">SetFace(Int32, Int32, Int32, Int32, Int32)</a></td><td>
Sets a quadrangular face at a specific index of the mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceList_ToIntArray">ToIntArray</a></td><td>
Copies all of the faces to a linear array of indices.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#meshfacelist-class">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />