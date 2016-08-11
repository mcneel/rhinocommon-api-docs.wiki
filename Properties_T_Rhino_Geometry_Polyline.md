# Polyline Properties
 

The <a href="T_Rhino_Geometry_Polyline">Polyline</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_Point3dList_BoundingBox">BoundingBox</a></td><td>
Even though this is a property, it is not a "fast" calculation. Every point is evaluated in order to get the bounding box of the list.
 (Inherited from <a href="T_Rhino_Collections_Point3dList">Point3dList</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_RhinoList_1_Capacity">Capacity</a></td><td>
Gets or sets the total number of elements the internal data structure can hold without resizing.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_RhinoList_1_Count">Count</a></td><td>
Gets the number of elements actually contained in the List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_RhinoList_1_First">First</a></td><td>
Gets or sets the first item in the list. This is synonymous to calling List[0].
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Polyline_IsClosed">IsClosed</a></td><td>
Gets a value that indicates whether this polyline is closed. 
The polyline is considered to be closed if its start is identical to its endpoint.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Polyline_IsValid">IsValid</a></td><td>
Gets a value that indicates whether this polyline is valid. 
Valid polylines have at least one segment, no Invalid points and no zero length segments.

Closed polylines with only two segments are also not considered valid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_RhinoList_1_Item">Item</a></td><td>
Gets or sets the element at the specified index.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_RhinoList_1_Last">Last</a></td><td>
Gets or sets the last item in the list. This is synonymous to calling List[Count-1].
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Polyline_Length">Length</a></td><td>
Gets the total length of the polyline.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_RhinoList_1_NullCount">NullCount</a></td><td>
Gets the number of null references (Nothing in Visual Basic) in this list. If T is a ValueType, this property always return zero.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Polyline_SegmentCount">SegmentCount</a></td><td>
Gets the number of segments for this polyline.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_Point3dList_X">X</a></td><td>
Returns an indexer with all X coordinates in this list.
 (Inherited from <a href="T_Rhino_Collections_Point3dList">Point3dList</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_Point3dList_Y">Y</a></td><td>
Returns an indexer with all Y coordinates in this list.
 (Inherited from <a href="T_Rhino_Collections_Point3dList">Point3dList</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_Point3dList_Z">Z</a></td><td>
Returns an indexer with all Z coordinates in this list.
 (Inherited from <a href="T_Rhino_Collections_Point3dList">Point3dList</a>.)</td></tr></table>&nbsp;
<a href="#polyline-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Polyline">Polyline Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />