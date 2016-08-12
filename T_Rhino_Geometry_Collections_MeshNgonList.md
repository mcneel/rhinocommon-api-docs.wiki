# MeshNgonList Class
 

Provides access to the ngons and n-gon related functionality of a Mesh. See also the <a href="P_Rhino_Geometry_Mesh_Ngons">Ngons</a> property for Ngon functionality details.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Geometry.Collections.MeshNgonList<br />
**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public class MeshNgonList : IList<MeshNgon>, 
	ICollection<MeshNgon>, IEnumerable<MeshNgon>, IEnumerable, 
	IList, ICollection, IReadOnlyList<MeshNgon>, IReadOnlyCollection<MeshNgon>
```

**VB**<br />
``` VB
Public Class MeshNgonList
	Implements IList(Of MeshNgon), ICollection(Of MeshNgon), 
	IEnumerable(Of MeshNgon), IEnumerable, IList, ICollection, 
	IReadOnlyList(Of MeshNgon), IReadOnlyCollection(Of MeshNgon)
```

The MeshNgonList type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshNgonList_Count">Count</a></td><td>
Gets or sets the number of mesh ngons.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshNgonList_Item">Item</a></td><td>
Returns the mesh ngon at the given index.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshNgonList_UnsignedCount">UnsignedCount</a></td><td>
Gets or sets the number of mesh ngons.</td></tr></table>&nbsp;
<a href="#meshngonlist-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshNgonList_AddNgon">AddNgon</a></td><td>
Appends a new ngon to the end of the mesh ngon list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshNgonList_AddNgons">AddNgons</a></td><td>
Appends a list of ngons to the end of the mesh ngon list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshNgonList_AddPlanarNgons">AddPlanarNgons(Double)</a></td><td>
Add an ngon for each group of connected coplanar faces.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshNgonList_AddPlanarNgons_1">AddPlanarNgons(Double, Int32, Int32, Boolean)</a></td><td>
Add an ngon for each group of connected coplanar faces.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshNgonList_Clear">Clear</a></td><td>
Clears the Ngon list on the mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshNgonList_GetEnumerator">GetEnumerator</a></td><td>
Gets an enumerator that yields all ngons in this collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshNgonList_GetNgon">GetNgon</a></td><td>
Returns the mesh ngon at the given index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshNgonList_GetNgonBoundary">GetNgonBoundary</a></td><td>
Get a list of vertices that form the boundary of a face set. This is often use to get n-gon boundaries.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshNgonList_GetNgonBoundingBox_1">GetNgonBoundingBox(Int32)</a></td><td>
Gets the bounding box of an ngon.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshNgonList_GetNgonBoundingBox">GetNgonBoundingBox(MeshNgon)</a></td><td>
Gets the bounding box of an ngon.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshNgonList_GetNgonCenter_1">GetNgonCenter(Int32)</a></td><td>
Gets the center point of an ngon. 
This the avarage of the corner points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshNgonList_GetNgonCenter">GetNgonCenter(MeshNgon)</a></td><td>
Gets the center point of an ngon. 
This the avarage of the corner points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshNgonList_Insert">Insert</a></td><td>
Inserts a mesh ngon at a defined index in this list.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshNgonList_NgonBoundaryVertexList">NgonBoundaryVertexList</a></td><td>
Get an ngon's boundary points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshNgonList_NgonIndexFromFaceIndex">NgonIndexFromFaceIndex</a></td><td>
Returns the index of a mesh ngon the face belongs to.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshNgonList_RemoveAt">RemoveAt</a></td><td>
Removes an ngon from the mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshNgonList_RemoveNgons">RemoveNgons</a></td><td>
Remove one or more ngons from the mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshNgonList_SetNgon">SetNgon</a></td><td>
Set an ngon in this list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#meshngonlist-class">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />