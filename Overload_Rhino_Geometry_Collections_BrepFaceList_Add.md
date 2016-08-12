# BrepFaceList.Add Method 
 


## Overload List
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_BrepFaceList_Add_1">Add(Int32)</a></td><td>
Create and add a new face to this list. An incomplete face is added. The caller must create and fill in the loops used by the face.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Collections_BrepFaceList_Add">Add(Surface)</a></td><td>
Add a new face to a brep. This creates a complete face with new vertices at the surface corners, new edges along the surface boundary, etc. The loop of the returned face has four trims that correspond to the south, east, north, and west side of the surface in that order. If you use this version of Add to add an exiting brep, then you are responsible for using a tool like JoinEdges() to hook the new face to its neighbors.</td></tr></table>&nbsp;
<a href="#brepfacelist.add-method">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_BrepFaceList">BrepFaceList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />