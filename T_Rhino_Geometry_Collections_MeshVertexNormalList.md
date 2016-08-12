# MeshVertexNormalList Class
 

Provides access to the Vertex Normals of a Mesh.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Geometry.Collections.MeshVertexNormalList<br />
**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public class MeshVertexNormalList : IList<Vector3f>, 
	ICollection<Vector3f>, IEnumerable<Vector3f>, IEnumerable, 
	IList, ICollection, IReadOnlyList<Vector3f>, IReadOnlyCollection<Vector3f>
```

**VB**<br />
``` VB
Public Class MeshVertexNormalList
	Implements IList(Of Vector3f), ICollection(Of Vector3f), 
	IEnumerable(Of Vector3f), IEnumerable, IList, ICollection, 
	IReadOnlyList(Of Vector3f), IReadOnlyCollection(Of Vector3f)
```

The MeshVertexNormalList type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshVertexNormalList_Capacity">Capacity</a></td><td>
Gets or sets the amount of vertex normals that the list can hold without resizing.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshVertexNormalList_Count">Count</a></td><td>
Gets or sets the number of mesh vertex normals.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshVertexNormalList_Item">Item</a></td><td>
Gets or sets the vertex at the given index. The index must be valid or an IndexOutOfRangeException will be thrown.</td></tr></table>&nbsp;
<a href="#meshvertexnormallist-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexNormalList_Add">Add(Vector3d)</a></td><td>
Adds a new vertex normal at the end of the list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexNormalList_Add_1">Add(Vector3f)</a></td><td>
Adds a new vertex normal at the end of the list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexNormalList_Add_2">Add(Double, Double, Double)</a></td><td>
Adds a new vertex normal at the end of the list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexNormalList_Add_3">Add(Single, Single, Single)</a></td><td>
Adds a new vertex normal at the end of the list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexNormalList_AddRange">AddRange</a></td><td>
Appends a collection of normal vectors.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexNormalList_Clear">Clear</a></td><td>
Clears the vertex normal collection on the mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexNormalList_ComputeNormals">ComputeNormals</a></td><td>
Computes the vertex normals based on the physical shape of the mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexNormalList_Destroy">Destroy</a></td><td>
Releases all memory allocated to store vertex normals. The list capacity will be 0 after this call. 
Subsequent calls can add new items.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexNormalList_Flip">Flip</a></td><td>
Reverses direction of all vertex normals 
This is the same as Mesh.Flip(true, false, false)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexNormalList_GetEnumerator">GetEnumerator</a></td><td>
Gets an enumerator that yields all normals (vectors) in this collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexNormalList_SetNormal">SetNormal(Int32, Vector3d)</a></td><td>
Sets or adds a vertex normal to the list. 
If [index] is less than [Count], the existing vertex normal at [index] will be modified.

If [index] equals [Count], a new vertex normal is appended to the end of the list.

If [index] is larger than [Count], the function will return false.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexNormalList_SetNormal_1">SetNormal(Int32, Vector3f)</a></td><td>
Sets or adds a vertex normal to the list. 
If [index] is less than [Count], the existing vertex normal at [index] will be modified.

If [index] equals [Count], a new vertex normal is appended to the end of the vertex list.

If [index] is larger than [Count], the function will return false.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexNormalList_SetNormal_2">SetNormal(Int32, Double, Double, Double)</a></td><td>
Sets or adds a vertex normal to the list. 
If [index] is less than [Count], the existing vertex normal at [index] will be modified.

If [index] equals [Count], a new vertex normal is appended to the end of the list.

If [index] is larger than [Count], the function will return false.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexNormalList_SetNormal_3">SetNormal(Int32, Single, Single, Single)</a></td><td>
Sets or adds a normal to the list. 
If [index] is less than [Count], the existing vertex normal at [index] will be modified.

If [index] equals [Count], a new vertex normal is appended to the end of the list.

If [index] is larger than [Count], the function will return false.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexNormalList_SetNormals">SetNormals</a></td><td>
Sets all normal vectors in one go. This method destroys the current normal array if it exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexNormalList_ToFloatArray">ToFloatArray</a></td><td>
Copies all vertex normals to a linear array of float in x,y,z order</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexNormalList_UnitizeNormals">UnitizeNormals</a></td><td>
Unitizes all vertex normals.</td></tr></table>&nbsp;
<a href="#meshvertexnormallist-class">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />