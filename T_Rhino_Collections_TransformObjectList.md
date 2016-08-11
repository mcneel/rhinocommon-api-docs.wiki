# TransformObjectList Class
 

Used by the TransformCommand and GetTransform classes.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Collections.TransformObjectList<br />
**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class TransformObjectList : IDisposable
```

**VB**<br />
``` VB
Public Class TransformObjectList
	Implements IDisposable
```

The TransformObjectList type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_TransformObjectList__ctor">TransformObjectList</a></td><td>
Initializes a new instance of the TransformObjectList class</td></tr></table>&nbsp;
<a href="#transformobjectlist-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_TransformObjectList_Count">Count</a></td><td>
Number of elements in this list</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_TransformObjectList_DisplayFeedbackEnabled">DisplayFeedbackEnabled</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_TransformObjectList_GripCount">GripCount</a></td><td>
Number of elements in grip list</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Collections_TransformObjectList_GripOwnerCount">GripOwnerCount</a></td><td>
Number of elements in grip owner list</td></tr></table>&nbsp;
<a href="#transformobjectlist-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_TransformObjectList_Add">Add(ObjRef)</a></td><td>
Add an ObjRef to this list. Use this to add Polyedges so the references are properly counted</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_TransformObjectList_Add_1">Add(RhinoObject)</a></td><td>
Add a RhinoObject to this list</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_TransformObjectList_AddObjects">AddObjects</a></td><td>
Add objects to list with a GetObject</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_TransformObjectList_Clear">Clear</a></td><td>
Remove all elements from this list</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_TransformObjectList_Dispose">Dispose()</a></td><td>
Releases all resources used by the TransformObjectList</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Collections_TransformObjectList_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the TransformObjectList and optionally releases the managed resources</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Collections_TransformObjectList_Finalize">Finalize</a></td><td> (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_TransformObjectList_GetBoundingBox">GetBoundingBox</a></td><td>
Gets the bounding box of all of the objects that this list contains.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_TransformObjectList_GripArray">GripArray</a></td><td>
Gets access to the GripObject array of the TransformObjectList object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_TransformObjectList_GripOwnerArray">GripOwnerArray</a></td><td>
Gets access to the GripOwner array of the TransformObjectList object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Collections_TransformObjectList_UpdateDisplayFeedbackTransform">UpdateDisplayFeedbackTransform</a></td><td /></tr></table>&nbsp;
<a href="#transformobjectlist-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />