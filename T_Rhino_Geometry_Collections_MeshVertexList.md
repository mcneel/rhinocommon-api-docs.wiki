# MeshVertexList Class
 

Provides access to the vertices and vertex-related functionality of a mesh.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Geometry.Collections.MeshVertexList<br />
**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public class MeshVertexList : IList<Point3f>, 
	ICollection<Point3f>, IEnumerable<Point3f>, IEnumerable, 
	IReadOnlyList<Point3f>, IReadOnlyCollection<Point3f>, IList, 
	ICollection
```

**VB**<br />
``` VB
Public Class MeshVertexList
	Implements IList(Of Point3f), ICollection(Of Point3f), 
	IEnumerable(Of Point3f), IEnumerable, IReadOnlyList(Of Point3f), 
	IReadOnlyCollection(Of Point3f), IList, ICollection
```

The MeshVertexList type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshVertexList_Capacity">Capacity</a></td><td>
Gets or sets the total number of vertices the internal data structure can hold without resizing.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshVertexList_Count">Count</a></td><td>
Gets or sets the number of mesh vertices.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshVertexList_Item">Item</a></td><td>
Gets or sets the vertex at the given index. The index must be valid or an IndexOutOfRangeException will be thrown.</td></tr></table>&nbsp;
<a href="#meshvertexlist-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_Add">Add(Point3d)</a></td><td>
Adds a new vertex to the end of the Vertex list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_Add_1">Add(Point3f)</a></td><td>
Adds a new vertex to the end of the Vertex list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_Add_2">Add(Double, Double, Double)</a></td><td>
Adds a new vertex to the end of the Vertex list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_Add_3">Add(Single, Single, Single)</a></td><td>
Adds a new vertex to the end of the Vertex list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_AddVertices">AddVertices(IEnumerable(Point3d))</a></td><td>
Adds a series of new vertices to the end of the vertex list. 
This overload accepts double-precision points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_AddVertices_1">AddVertices(IEnumerable(Point3f))</a></td><td>
Adds a series of new vertices to the end of the vertex list. 
This overload accepts single-precision points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_Align_1">Align(Double, IEnumerable(Boolean))</a></td><td>
Moves mesh vertices that belong to naked edges to neighboring vertices, within the specified distance. 
This forces unaligned mesh vertices to the same location and is helpful to clean meshes for 3D printing.

See the 
```
_AlignMeshVertices
```
 Rhino command for more information.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_Align">Align(IEnumerable(Mesh), Double, IEnumerable(IEnumerable(Boolean)))</a></td><td>
Moves mesh vertices that belong to naked edges to neighboring vertices, within the specified distance. 
This forces unaligned mesh vertices to the same location and is helpful to clean meshes for 3D printing.

See the 
```
_AlignMeshVertices
```
 Rhino command for more information.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_Clear">Clear</a></td><td>
Clears the Vertex list on the mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_CombineIdentical">CombineIdentical</a></td><td>
Merges identical vertices.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_CullUnused">CullUnused</a></td><td>
Removes all vertices that are currently not used by the Face list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_Destroy">Destroy</a></td><td>
Releases all memory allocated to store faces. The list capacity will be 0 after this call. 
Subsequent calls can add new items.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_GetConnectedVertices">GetConnectedVertices</a></td><td>
Gets indices of all vertices that form "edges" with a given vertex index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_GetEnumerator">GetEnumerator</a></td><td>
Gets an enumerator that yields all mesh vertices (points) in this collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_GetTopologicalIndenticalVertices">GetTopologicalIndenticalVertices</a></td><td>
Gets a list of other vertices which are "topologically" identical to this vertex.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_GetVertexFaces">GetVertexFaces</a></td><td>
Gets a list of all of the faces that share a given vertex.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_Hide">Hide</a></td><td>
Hides the vertex at the given index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_HideAll">HideAll</a></td><td>
Hides all vertices in the mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_IsHidden">IsHidden</a></td><td>
Gets a value indicating whether or not a vertex is hidden.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_Remove">Remove(IEnumerable(Int32), Boolean)</a></td><td>
Removes the vertices at the given indices and all faces that reference those vertices.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_Remove_1">Remove(Int32, Boolean)</a></td><td>
Removes the vertex at the given index and all faces that reference that index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_SetVertex">SetVertex(Int32, Point3d)</a></td><td>
Sets or adds a vertex to the Vertex List. 
If [index] is less than [Count], the existing vertex at [index] will be modified.

If [index] equals [Count], a new vertex is appended to the end of the vertex list.

If [index] is larger than [Count], the function will return false.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_SetVertex_1">SetVertex(Int32, Point3f)</a></td><td>
Sets or adds a vertex to the Vertex List. 
If [index] is less than [Count], the existing vertex at [index] will be modified.

If [index] equals [Count], a new vertex is appended to the end of the vertex list.

If [index] is larger than [Count], the function will return false.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_SetVertex_2">SetVertex(Int32, Double, Double, Double)</a></td><td>
Sets or adds a vertex to the Vertex List. 
If [index] is less than [Count], the existing vertex at [index] will be modified.

If [index] equals [Count], a new vertex is appended to the end of the vertex list.

If [index] is larger than [Count], the function will return false.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_SetVertex_3">SetVertex(Int32, Single, Single, Single)</a></td><td>
Sets or adds a vertex to the Vertex List. 
If [index] is less than [Count], the existing vertex at [index] will be modified.

If [index] equals [Count], a new vertex is appended to the end of the vertex list.

If [index] is larger than [Count], the function will return false.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_Show">Show</a></td><td>
Shows the vertex at the given index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_ShowAll">ShowAll</a></td><td>
Shows all vertices in the mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_ToFloatArray">ToFloatArray</a></td><td>
Copies all vertices to a linear array of float in x,y,z order</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_ToPoint3dArray">ToPoint3dArray</a></td><td>
Copies all vertices to a new array of <a href="T_Rhino_Geometry_Point3d">Point3d</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexList_ToPoint3fArray">ToPoint3fArray</a></td><td>
Copies all vertices to a new array of <a href="T_Rhino_Geometry_Point3f">Point3f</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#meshvertexlist-class">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />