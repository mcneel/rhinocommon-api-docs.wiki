# MeshTextureCoordinateList Class
 

Provides access to the Vertex Texture coordinates of a Mesh.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Geometry.Collections.MeshTextureCoordinateList<br />
**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public class MeshTextureCoordinateList : IList<Point2f>, 
	ICollection<Point2f>, IEnumerable<Point2f>, IEnumerable, 
	IList, ICollection, IReadOnlyList<Point2f>, IReadOnlyCollection<Point2f>
```

**VB**<br />
``` VB
Public Class MeshTextureCoordinateList
	Implements IList(Of Point2f), ICollection(Of Point2f), 
	IEnumerable(Of Point2f), IEnumerable, IList, ICollection, 
	IReadOnlyList(Of Point2f), IReadOnlyCollection(Of Point2f)
```

The MeshTextureCoordinateList type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshTextureCoordinateList_Capacity">Capacity</a></td><td>
Gets or sets the total number of texture coordinates the internal data structure can hold without resizing.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshTextureCoordinateList_Count">Count</a></td><td>
Gets or sets the number of texture coordinates.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_MeshTextureCoordinateList_Item">Item</a></td><td>
Gets or sets the texture coordinate at the given index. The index must be valid or an IndexOutOfRangeException will be thrown.</td></tr></table>&nbsp;
<a href="#meshtexturecoordinatelist-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshTextureCoordinateList_Add">Add(Point2f)</a></td><td>
Adds a new texture coordinate to the end of the Texture list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshTextureCoordinateList_Add_1">Add(Point3d)</a></td><td>
Adds a new texture coordinate to the end of the Texture list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshTextureCoordinateList_Add_2">Add(Double, Double)</a></td><td>
Adds a new texture coordinate to the end of the Texture list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshTextureCoordinateList_Add_3">Add(Single, Single)</a></td><td>
Adds a new texture coordinate to the end of the Texture list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshTextureCoordinateList_AddRange">AddRange</a></td><td>
Appends an array of texture coordinates.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshTextureCoordinateList_Clear">Clear</a></td><td>
Clears the Texture Coordinate list on the mesh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshTextureCoordinateList_Destroy">Destroy</a></td><td>
Releases all memory allocated to store texture coordinates. The list capacity will be 0 after this call. 
Subsequent calls can add new items.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshTextureCoordinateList_GetEnumerator">GetEnumerator</a></td><td>
Gets an enumerator that yields all texture coordinates in this collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshTextureCoordinateList_NormalizeTextureCoordinates">NormalizeTextureCoordinates</a></td><td>
Scales the texture coordinates so the texture domains are [0,1] and eliminate any texture rotations.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshTextureCoordinateList_ReverseTextureCoordinates">ReverseTextureCoordinates</a></td><td>
Reverses one coordinate direction of the texture coordinates. 
The region of the bitmap the texture uses does not change. Either Us or Vs direction is flipped.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshTextureCoordinateList_SetTextureCoordinate">SetTextureCoordinate(Int32, Point2f)</a></td><td>
Sets or adds a texture coordinate to the Texture Coordinate List. 
If [index] is less than [Count], the existing coordinate at [index] will be modified.

If [index] equals [Count], a new coordinate is appended to the end of the coordinate list.

If [index] is larger than [Count], the function will return false.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshTextureCoordinateList_SetTextureCoordinate_1">SetTextureCoordinate(Int32, Point3f)</a></td><td>
Sets or adds a texture coordinate to the Texture Coordinate List. 
If [index] is less than [Count], the existing coordinate at [index] will be modified.

If [index] equals [Count], a new coordinate is appended to the end of the coordinate list.

If [index] is larger than [Count], the function will return false.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshTextureCoordinateList_SetTextureCoordinate_2">SetTextureCoordinate(Int32, Double, Double)</a></td><td>
Sets or adds a texture coordinate to the Texture Coordinate List. 
If [index] is less than [Count], the existing coordinate at [index] will be modified.

If [index] equals [Count], a new coordinate is appended to the end of the coordinate list.

If [index] is larger than [Count], the function will return false.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshTextureCoordinateList_SetTextureCoordinate_3">SetTextureCoordinate(Int32, Single, Single)</a></td><td>
Sets or adds a texture coordinate to the Texture Coordinate List. 
If [index] is less than [Count], the existing coordinate at [index] will be modified.

If [index] equals [Count], a new coordinate is appended to the end of the coordinate list.

If [index] is larger than [Count], the function will return false.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshTextureCoordinateList_SetTextureCoordinates">SetTextureCoordinates(Point2f[])</a></td><td>
Sets all texture coordinates in one go.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshTextureCoordinateList_SetTextureCoordinates_1">SetTextureCoordinates(TextureMapping)</a></td><td>
Set all texture coordinates based on a texture mapping function</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshTextureCoordinateList_ToFloatArray">ToFloatArray</a></td><td>
Copies all vertices to a linear array of float in u,v order</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_MeshTextureCoordinateList_TransposeTextureCoordinates">TransposeTextureCoordinates</a></td><td>
Transposes texture coordinates. 
The region of the bitmap the texture uses does not change. All texture coordinates rows (Us) become columns (Vs), and vice versa.</td></tr></table>&nbsp;
<a href="#meshtexturecoordinatelist-class">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />