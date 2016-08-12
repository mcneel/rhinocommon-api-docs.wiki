# Polyline Class
 

Represents an ordered set of points connected by linear segments. 
Polylines are closed if start and end points coincide.



## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Rhino_Collections_RhinoList_1">Rhino.Collections.RhinoList</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_Collections_Point3dList">Rhino.Collections.Point3dList</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Rhino.Geometry.Polyline<br />
**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public class Polyline : Point3dList
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Class Polyline
	Inherits Point3dList
```

The Polyline type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Polyline__ctor">Polyline()</a></td><td>
Initializes a new empty polyline.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Polyline__ctor_2">Polyline(Int32)</a></td><td>
Initializes a new empty polyline with an initial capacity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Polyline__ctor_1">Polyline(IEnumerable(Point3d))</a></td><td>
Initializes a new polyline from a collection of points.</td></tr></table>&nbsp;
<a href="#polyline-class">Back to Top</a>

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
<a href="#polyline-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_Add">Add(T)</a></td><td>
Adds an object to the end of the List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Collections_Point3dList_Add">Add(Double, Double, Double)</a></td><td>
Adds a Point3d to the end of the list with given x,y,z coordinates.
 (Inherited from <a href="T_Rhino_Collections_Point3dList">Point3dList</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_AddRange">AddRange(IEnumerable(T))</a></td><td>
Adds the elements of the specified collection to the end of the List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_AddRange_1">AddRange(IEnumerable)</a></td><td>
Adds the elements of the specified collection to the end of the List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_AsReadOnly">AsReadOnly</a></td><td>
Constructs a read-only wrapper of this class.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_BinarySearch_1">BinarySearch(T)</a></td><td>
Searches the entire sorted List for an element using the default comparer and returns the zero-based index of the element.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_BinarySearch_2">BinarySearch(T, IComparer(T))</a></td><td>
Searches the entire sorted List for an element using the specified comparer and returns the zero-based index of the element.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_BinarySearch">BinarySearch(Int32, Int32, T, IComparer(T))</a></td><td>
Searches the entire sorted List for an element using the specified comparer and returns the zero-based index of the element.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Polyline_BreakAtAngles">BreakAtAngles</a></td><td>
Breaks this polyline into sections at sharp kinks. Closed polylines will also be broken at the first and last vertex.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Polyline_CenterPoint">CenterPoint</a></td><td>
Compute the center point of the polyline as the weighted average of all segments.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_Clear">Clear</a></td><td>
Removes all elements from the List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_Point3dList_ClosestIndex">ClosestIndex</a></td><td>
Finds the index of the point that is closest to a test point in this list.
 (Inherited from <a href="T_Rhino_Collections_Point3dList">Point3dList</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Polyline_ClosestParameter">ClosestParameter</a></td><td>
Gets the parameter along the polyline which is closest to a test-point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Polyline_ClosestPoint">ClosestPoint</a></td><td>
Gets the point on the polyline which is closest to a test-point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Polyline_CollapseShortSegments">CollapseShortSegments</a></td><td>
Collapses all segments until none are shorter than tolerance. This function is significantly slower than DeleteShortSegments, since it recursively operates on the shortest segment. When a segment is collapsed the end-points are placed in the center of the segment.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_Contains">Contains</a></td><td>
Determines whether an element is in the List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_ConvertAll__1">ConvertAll(TOutput)</a></td><td>
Aggregates all results of a conversion function over this table into a new list.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_CopyTo_1">CopyTo(T[])</a></td><td>
Copies the entire List to a compatible one-dimensional array, starting at the beginning of the target array.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_CopyTo_2">CopyTo(T[], Int32)</a></td><td>
Copies the entire List to a compatible one-dimensional array, starting at the specified index of the target array.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_CopyTo">CopyTo(Int32, T[], Int32, Int32)</a></td><td>
Copies a range of elements from the List to a compatible one-dimensional array, starting at the specified index of the target array.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Polyline_DeleteShortSegments">DeleteShortSegments</a></td><td>
Removes all points that are closer than tolerance to the previous point. 
Start and end points are left intact.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_Exists">Exists</a></td><td>
Determines whether the List contains elements that match the conditions defined by the specified predicate.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_Find">Find</a></td><td>
Searches for an element that matches the conditions defined by the specified predicate, and returns the first occurrence within the entire List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_FindAll">FindAll</a></td><td>
Retrieves all the elements that match the conditions defined by the specified predicate.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_FindIndex_2">FindIndex(Predicate(T))</a></td><td>
Searches for an element that matches the conditions defined by the specified predicate, and returns the zero-based index of the first occurrence within the entire List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_FindIndex_1">FindIndex(Int32, Predicate(T))</a></td><td>
Searches for an element that matches the conditions defined by the specified predicate, and returns the zero-based index of the first occurrence within the entire List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_FindIndex">FindIndex(Int32, Int32, Predicate(T))</a></td><td>
Searches for an element that matches the conditions defined by the specified predicate, and returns the zero-based index of the first occurrence within the range of elements in the List that extends from the specified index to the last element.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_FindLast">FindLast</a></td><td>
Searches for an element that matches the conditions defined by the specified predicate, and returns the last occurrence within the entire List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_FindLastIndex_2">FindLastIndex(Predicate(T))</a></td><td>
Searches for an element that matches the conditions defined by the specified predicate, and returns the zero-based index of the last occurrence within the entire List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_FindLastIndex_1">FindLastIndex(Int32, Predicate(T))</a></td><td>
Searches for an element that matches the conditions defined by the specified predicate, and returns the zero-based index of the last occurrence within the entire List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_FindLastIndex">FindLastIndex(Int32, Int32, Predicate(T))</a></td><td>
Searches for an element that matches the conditions defined by the specified predicate, and returns the zero-based index of the last occurrence within the entire List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_ForEach">ForEach</a></td><td>
Performs the specified action on each element of the List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_GetEnumerator">GetEnumerator</a></td><td>
Constructs an enumerator that is capable of iterating over all items in this list.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_GetRange">GetRange</a></td><td>
Constructs a shallow copy of a range of elements in the source List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Polyline_GetSegments">GetSegments</a></td><td>
Constructs an array of line segments that make up the entire polyline.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_IndexOf">IndexOf(T)</a></td><td>
Searches for the specified object and returns the zero-based index of the first occurrence within the entire List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_IndexOf_1">IndexOf(T, Int32)</a></td><td>
Searches for the specified object and returns the zero-based index of the first occurrence within the range of elements in the List that extends from the specified index to the last element.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_IndexOf_2">IndexOf(T, Int32, Int32)</a></td><td>
Searches for the specified object and returns the zero-based index of the first occurrence within the range of elements in the List that starts at the specified index and contains the specified number of elements.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_Insert">Insert</a></td><td>
Inserts an element into the List at the specified index.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_InsertRange">InsertRange</a></td><td>
Inserts the elements of a collection into the List at the specified index.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Polyline_IsClosedWithinTolerance">IsClosedWithinTolerance</a></td><td>
Determines whether the polyline is closed, provided a tolerance value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_LastIndexOf">LastIndexOf(T)</a></td><td>
Searches for the specified object and returns the zero-based index of the last occurrence within the entire List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_LastIndexOf_1">LastIndexOf(T, Int32)</a></td><td>
Searches for the specified object and returns the zero-based index of the last occurrence within the range of elements in the List that extends from the first element to the specified index.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_LastIndexOf_2">LastIndexOf(T, Int32, Int32)</a></td><td>
Searches for the specified object and returns the zero-based index of the last occurrence within the range of elements in the List that contains the specified number of elements and ends at the specified index.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Polyline_PointAt">PointAt</a></td><td>
Gets the point on the polyline at the given parameter. The integer part of the parameter indicates the index of the segment.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Polyline_ReduceSegments">ReduceSegments</a></td><td>
Constructs a reduction of this polyline by recursively removing the least significant segments.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_RemapIndex">RemapIndex</a></td><td>
Remap an index in the infinite range onto the List index range.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_Remove">Remove</a></td><td>
Removes the first occurrence of a specific object from the List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_RemoveAll">RemoveAll</a></td><td>
Removes the all the elements that match the conditions defined by the specified predicate.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_RemoveAt">RemoveAt</a></td><td>
Removes the element at the specified index of the List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_RemoveNulls">RemoveNulls</a></td><td>
Removes all elements from the List that are null references (Nothing in Visual Basic). This function will not do anything if T is not a Reference type.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_RemoveRange">RemoveRange</a></td><td>
Removes a range of elements from the List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_Reverse">Reverse()</a></td><td>
Reverses the order of the elements in the entire List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_Reverse_1">Reverse(Int32, Int32)</a></td><td>
Reverses the order of the elements in the specified range.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Polyline_SegmentAt">SegmentAt</a></td><td>
Gets the line segment at the given index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_Point3dList_SetAllX">SetAllX</a></td><td>
Set all the X values for the points to a single value
 (Inherited from <a href="T_Rhino_Collections_Point3dList">Point3dList</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_Point3dList_SetAllY">SetAllY</a></td><td>
Set all the Y values for the points to a single value
 (Inherited from <a href="T_Rhino_Collections_Point3dList">Point3dList</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_Point3dList_SetAllZ">SetAllZ</a></td><td>
Set all the Z values for the points to a single value
 (Inherited from <a href="T_Rhino_Collections_Point3dList">Point3dList</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Polyline_Smooth">Smooth</a></td><td>
Smoothens the polyline segments by averaging adjacent vertices. Smoothing requires a polyline with exclusively valid vertices.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_Sort">Sort()</a></td><td>
Sorts the elements in the entire List using the default comparer.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_Sort_1">Sort(IComparer(T))</a></td><td>
Sorts the elements in the entire list using the specified System.Comparison(T)
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_Sort_2">Sort(Comparison(T))</a></td><td>
Sorts the elements in the entire list using the specified comparer.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_Sort_3">Sort(Double[])</a></td><td>
Sort this list based on a list of numeric keys of equal length. The keys array will not be altered.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_Sort_5">Sort(Int32[])</a></td><td>
Sort this list based on a list of numeric keys of equal length. The keys array will not be altered.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_Sort_4">Sort(Int32, Int32, IComparer(T))</a></td><td>
Sorts the elements in a range of elements in list using the specified comparer.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Polyline_TangentAt">TangentAt</a></td><td>
Gets the unit tangent vector along the polyline at the given parameter. The integer part of the parameter indicates the index of the segment.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_ToArray">ToArray</a></td><td>
Constructs an array that contains all items in this list.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Polyline_ToNurbsCurve">ToNurbsCurve</a></td><td>
Constructs a nurbs curve representation of this polyline.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_Point3dList_Transform">Transform</a></td><td>
Applies a transform to all the points in the list.
 (Inherited from <a href="T_Rhino_Collections_Point3dList">Point3dList</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Polyline_TriangulateClosedPolyline">TriangulateClosedPolyline</a></td><td>
Attempts to create a list of triangles which represent a triangulation of a closed polyline</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Polyline_Trim">Trim</a></td><td>
Constructs a polyline out of a parameter subdomain in this curve.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_TrimExcess">TrimExcess</a></td><td>
Sets the capacity to the actual number of elements in the List, if that number is less than a threshold value.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_TrueForAll">TrueForAll</a></td><td>
Determines whether every element in the List matches the conditions defined by the specified predicate.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr></table>&nbsp;
<a href="#polyline-class">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />