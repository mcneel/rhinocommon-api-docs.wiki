# BrepFaceList Class
 

Provides access to all the Faces in a Brep object.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Geometry.Collections.BrepFaceList<br />
**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public class BrepFaceList : IEnumerable<BrepFace>, 
	IEnumerable
```

**VB**<br />
``` VB
Public Class BrepFaceList
	Implements IEnumerable(Of BrepFace), IEnumerable
```

The BrepFaceList type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_BrepFaceList_Count">Count</a></td><td>
Gets the number of brep faces.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Collections_BrepFaceList_Item">Item</a></td><td>
Gets the BrepFace at the given index. The index must be valid or an IndexOutOfRangeException will be thrown.</td></tr></table>&nbsp;
<a href="#brepfacelist-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_BrepFaceList_Add_1">Add(Int32)</a></td><td>
Create and add a new face to this list. An incomplete face is added. The caller must create and fill in the loops used by the face.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_BrepFaceList_Add">Add(Surface)</a></td><td>
Add a new face to a brep. This creates a complete face with new vertices at the surface corners, new edges along the surface boundary, etc. The loop of the returned face has four trims that correspond to the south, east, north, and west side of the surface in that order. If you use this version of Add to add an exiting brep, then you are responsible for using a tool like JoinEdges() to hook the new face to its neighbors.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_BrepFaceList_AddConeFace">AddConeFace</a></td><td>
Add a new face to the brep whose surface geometry is a ruled cone with the edge as the base and the vertex as the apex point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_BrepFaceList_AddRuledFace">AddRuledFace</a></td><td>
Add a new face to the brep whose surface geometry is a ruled surface between two edges.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_BrepFaceList_ExtractFace">ExtractFace</a></td><td>
Extracts a face from a Brep.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_BrepFaceList_Flip">Flip</a></td><td>
Flips the orientation of faces.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_BrepFaceList_GetEnumerator">GetEnumerator</a></td><td>
Gets an enumerators that yields <a href="T_Rhino_Geometry_BrepFace">BrepFace</a> objects.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_BrepFaceList_RemoveAt">RemoveAt</a></td><td>
Deletes a face at a specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_BrepFaceList_RemoveSlits">RemoveSlits</a></td><td>
Remove slit trims and slit boundaries from each face.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_BrepFaceList_ShrinkFaces">ShrinkFaces</a></td><td>
Shrinks all the faces in this Brep. Sometimes the surfaces extend far beyond the trimming boundaries of the Brep Face. This function will remove those portions of the surfaces that are not used.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_BrepFaceList_SplitBipolarFaces">SplitBipolarFaces</a></td><td>
Splits surfaces with two singularities, like spheres, so the results have at most one singularity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_BrepFaceList_SplitClosedFaces">SplitClosedFaces</a></td><td>
Splits closed surfaces so they are not closed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_BrepFaceList_SplitFaceAtTangents">SplitFaceAtTangents</a></td><td>
Splits the face of a Brep at tangent locations.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_BrepFaceList_SplitFacesAtTangents">SplitFacesAtTangents</a></td><td>
Splits all of the faces of a Brep at tangent locations.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_BrepFaceList_SplitKinkyFace">SplitKinkyFace</a></td><td>
Splits a single face into G1 pieces.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_BrepFaceList_SplitKinkyFaces">SplitKinkyFaces()</a></td><td>
Splits any faces with creases into G1 pieces.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_BrepFaceList_SplitKinkyFaces_1">SplitKinkyFaces(Double)</a></td><td>
Splits any faces with creases into G1 pieces.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_BrepFaceList_SplitKinkyFaces_2">SplitKinkyFaces(Double, Boolean)</a></td><td>
Splits any faces with creases into G1 pieces.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_BrepFaceList_StandardizeFaceSurface">StandardizeFaceSurface</a></td><td>
Standardizes the relationship between a BrepFace and the 3d surface it uses. When done, the face will be the only face that references its 3d surface, and the orientations of the face and 3d surface will be the same.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_BrepFaceList_StandardizeFaceSurfaces">StandardizeFaceSurfaces</a></td><td>
Standardize all faces in the brep.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#brepfacelist-class">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />