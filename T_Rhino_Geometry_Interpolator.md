# Interpolator Class
 

Exposes a set of standard numeric interpolation algorithms.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Rhino_Collections_RhinoList_1">Rhino.Collections.RhinoList</a>(<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;Rhino.Geometry.Interpolator<br />
**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public class Interpolator : RhinoList<double>
```

**VB**<br />
``` VB
Public Class Interpolator
	Inherits RhinoList(Of Double)
```

The Interpolator type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interpolator__ctor">Interpolator()</a></td><td>
Constructs a new, empty Interpolator.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interpolator__ctor_2">Interpolator(IEnumerable(Double))</a></td><td>
Constructs an Interpolator from a collection of numbers.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interpolator__ctor_3">Interpolator(Int32)</a></td><td>
Constructs an empty Interpolator with a certain capacity.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interpolator__ctor_1">Interpolator(RhinoList(Double))</a></td><td>
Copy all the numbers from an existing RhinoList.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interpolator__ctor_4">Interpolator(Int32, Double)</a></td><td>
Constructs a new Interpolator with a specified amount of numbers.</td></tr></table>&nbsp;
<a href="#interpolator-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_RhinoList_1_Capacity">Capacity</a></td><td>
Gets or sets the total number of elements the internal data structure can hold without resizing.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_RhinoList_1_Count">Count</a></td><td>
Gets the number of elements actually contained in the List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Interpolator_Cyclical">Cyclical</a></td><td>
Gets or sets a value indicating whether or not the values inside this Interpolator are to be treated as cyclical (i.e. circular).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_RhinoList_1_First">First</a></td><td>
Gets or sets the first item in the list. This is synonymous to calling List[0].
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_RhinoList_1_Item">Item</a></td><td>
Gets or sets the element at the specified index.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_RhinoList_1_Last">Last</a></td><td>
Gets or sets the last item in the list. This is synonymous to calling List[Count-1].
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_RhinoList_1_NullCount">NullCount</a></td><td>
Gets the number of null references (Nothing in Visual Basic) in this list. If T is a ValueType, this property always return zero.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr></table>&nbsp;
<a href="#interpolator-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_Add">Add</a></td><td>
Adds an object to the end of the List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_AddRange">AddRange(IEnumerable(T))</a></td><td>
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
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_Clear">Clear</a></td><td>
Removes all elements from the List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_Contains">Contains</a></td><td>
Determines whether an element is in the List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_ConvertAll__1">ConvertAll(TOutput)</a></td><td>
Aggregates all results of a conversion function over this table into a new list.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_CopyTo_1">CopyTo(T[])</a></td><td>
Copies the entire List to a compatible one-dimensional array, starting at the beginning of the target array.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_CopyTo_2">CopyTo(T[], Int32)</a></td><td>
Copies the entire List to a compatible one-dimensional array, starting at the specified index of the target array.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_CopyTo">CopyTo(Int32, T[], Int32, Int32)</a></td><td>
Copies a range of elements from the List to a compatible one-dimensional array, starting at the specified index of the target array.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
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
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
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
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interpolator_InterpolateCatmullRom">InterpolateCatmullRom</a></td><td>
Sample the list of numbers with Catmull-Rom interpolation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interpolator_InterpolateCosine">InterpolateCosine</a></td><td>
Sample the list of numbers with cosine interpolation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interpolator_InterpolateCubic">InterpolateCubic</a></td><td>
Sample the list of numbers with cubic interpolation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interpolator_InterpolateLinear">InterpolateLinear</a></td><td>
Sample the list of numbers with linear interpolation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interpolator_InterpolateNearestNeighbour">InterpolateNearestNeighbour</a></td><td>
Sample the list of numbers with Nearest Neighbour interpolation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_LastIndexOf">LastIndexOf(T)</a></td><td>
Searches for the specified object and returns the zero-based index of the last occurrence within the entire List.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_LastIndexOf_1">LastIndexOf(T, Int32)</a></td><td>
Searches for the specified object and returns the zero-based index of the last occurrence within the range of elements in the List that extends from the first element to the specified index.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_LastIndexOf_2">LastIndexOf(T, Int32, Int32)</a></td><td>
Searches for the specified object and returns the zero-based index of the last occurrence within the range of elements in the List that contains the specified number of elements and ends at the specified index.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_RemapIndex">RemapIndex</a></td><td>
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
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_Sort">Sort()</a></td><td>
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
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_ToArray">ToArray</a></td><td>
Constructs an array that contains all items in this list.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_TrimExcess">TrimExcess</a></td><td>
Sets the capacity to the actual number of elements in the List, if that number is less than a threshold value.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_RhinoList_1_TrueForAll">TrueForAll</a></td><td>
Determines whether every element in the List matches the conditions defined by the specified predicate.
 (Inherited from <a href="T_Rhino_Collections_RhinoList_1">RhinoList(T)</a>.)</td></tr></table>&nbsp;
<a href="#interpolator-class">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />