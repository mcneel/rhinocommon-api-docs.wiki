# MeshFaceNormalList Class
 

Provides access to the Face normals of a Mesh.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Geometry.Collections.MeshFaceNormalList<br />
**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public class MeshFaceNormalList : IList<Vector3f>, 
	ICollection<Vector3f>, IEnumerable<Vector3f>, IEnumerable, 
	IList, ICollection, IReadOnlyList<Vector3f>, IReadOnlyCollection<Vector3f>
```

**VB**<br />
``` VB
Public Class MeshFaceNormalList
	Implements IList(Of Vector3f), ICollection(Of Vector3f), 
	IEnumerable(Of Vector3f), IEnumerable, IList, ICollection, 
	IReadOnlyList(Of Vector3f), IReadOnlyCollection(Of Vector3f)
```

The MeshFaceNormalList type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshFaceNormalList_Capacity">Capacity</a></td><td>
Gets or sets the total number of face normals the internal data structure can hold without resizing.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshFaceNormalList_Count">Count</a></td><td>
Gets or sets the number of mesh face normals.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshFaceNormalList_Item">Item</a></td><td>
Gets or sets the face normal at the given face index. The index must be valid or an IndexOutOfRangeException will be thrown.</td></tr></table>&nbsp;
<a href="#meshfacenormallist-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceNormalList_AddFaceNormal">AddFaceNormal(Vector3d)</a></td><td>
Appends a face normal to the list of mesh face normals.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceNormalList_AddFaceNormal_1">AddFaceNormal(Vector3f)</a></td><td>
Appends a face normal to the list of mesh face normals.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceNormalList_AddFaceNormal_2">AddFaceNormal(Double, Double, Double)</a></td><td>
Appends a face normal to the list of mesh face normals.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceNormalList_AddFaceNormal_3">AddFaceNormal(Single, Single, Single)</a></td><td>
Appends a face normal to the list of mesh face normals.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceNormalList_Clear">Clear</a></td><td>
Clears the Face Normal list on the mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceNormalList_ComputeFaceNormals">ComputeFaceNormals</a></td><td>
Computes all the face normals for this mesh based on the physical shape of the mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceNormalList_Destroy">Destroy</a></td><td>
Releases all memory allocated to store face normals. The list capacity will be 0 after this call. 
Subsequent calls can add new items.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceNormalList_GetEnumerator">GetEnumerator</a></td><td>
Gets an enumerator that yields all normals (vectors) in this collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceNormalList_SetFaceNormal">SetFaceNormal(Int32, Vector3d)</a></td><td>
Sets a face normal vector at an index using a single-precision vector.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceNormalList_SetFaceNormal_1">SetFaceNormal(Int32, Vector3f)</a></td><td>
Sets a face normal vector at an index using a single-precision vector.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceNormalList_SetFaceNormal_2">SetFaceNormal(Int32, Double, Double, Double)</a></td><td>
Sets a face normal vector at an index using three double-precision numbers.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceNormalList_SetFaceNormal_3">SetFaceNormal(Int32, Single, Single, Single)</a></td><td>
Sets a face normal vector at an index using three single-precision numbers.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshFaceNormalList_UnitizeFaceNormals">UnitizeFaceNormals</a></td><td>
Unitizes all the existing face normals.</td></tr></table>&nbsp;
<a href="#meshfacenormallist-class">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />