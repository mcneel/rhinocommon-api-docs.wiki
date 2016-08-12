# MeshVertexStatusList Class
 

Provides access to status information relative to components of a mesh.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Geometry.Collections.MeshVertexStatusList<br />
**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public class MeshVertexStatusList : IList<bool>, 
	ICollection<bool>, IEnumerable<bool>, IEnumerable, IList, 
	ICollection, IReadOnlyList<bool>, IReadOnlyCollection<bool>
```

**VB**<br />
``` VB
Public Class MeshVertexStatusList
	Implements IList(Of Boolean), ICollection(Of Boolean), 
	IEnumerable(Of Boolean), IEnumerable, IList, ICollection, 
	IReadOnlyList(Of Boolean), IReadOnlyCollection(Of Boolean)
```

The MeshVertexStatusList type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshVertexStatusList_Capacity">Capacity</a></td><td>
Gets or sets the total number of hidden vertex information the internal data structure can hold without resizing.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshVertexStatusList_Count">Count</a></td><td>
Gets or sets the number of hidden vertices. For this to be a valid part of a mesh, this count should be the same as the one of mesh vertices.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshVertexStatusList_HiddenCount">HiddenCount</a></td><td>
Gets a value indicating how many vertices have been set to hidden.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshVertexStatusList_Item">Item</a></td><td>
Gets or sets the hidden value at the given index. The index must be valid or an IndexOutOfRangeException will be thrown.</td></tr></table>&nbsp;
<a href="#meshvertexstatuslist-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexStatusList_Add">Add</a></td><td>
Adds a new flag at the end of the list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexStatusList_AddRange">AddRange</a></td><td>
Appends an array, a list or any enumerable of flags to the end of the list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexStatusList_Clear">Clear</a></td><td>
Clears the hidden vertex list on the mesh. This results in a fully visible mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexStatusList_Contains">Contains</a></td><td>
Determines if some vertices are hidden or some are shown.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexStatusList_CopyTo">CopyTo</a></td><td>
Copies to an array, starting at an index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexStatusList_Destroy">Destroy</a></td><td>
Releases all memory allocated to store hidden vertices. The list capacity will be 0 after this call. 
Vertices will be immediately considered visible.

Subsequent calls can add new items.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshVertexStatusList_GetEnumerator">GetEnumerator</a></td><td>
Gets an enumerator that yields all flags in this collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#meshvertexstatuslist-class">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />