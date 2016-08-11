# MouseCallback Class
 

Used for intercepting mouse events in the Rhino views.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.UI.MouseCallback<br />
**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public abstract class MouseCallback
```

**VB**<br />
``` VB
Public MustInherit Class MouseCallback
```

The MouseCallback type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_UI_MouseCallback__ctor">MouseCallback</a></td><td>
Initializes a new instance of the MouseCallback class</td></tr></table>&nbsp;
<a href="#mousecallback-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_UI_MouseCallback_Enabled">Enabled</a></td><td /></tr></table>&nbsp;
<a href="#mousecallback-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_UI_MouseCallback_OnMouseDoubleClick">OnMouseDoubleClick</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_UI_MouseCallback_OnMouseDown">OnMouseDown</a></td><td>
Called at the beginning of handling of a mouse down event in Rhino. If you don't want the default Rhino functionality to be run, then set Cancel to true on the passed in event args Base class implementation of this function does nothing</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_UI_MouseCallback_OnMouseEnter">OnMouseEnter</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_UI_MouseCallback_OnMouseHover">OnMouseHover</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_UI_MouseCallback_OnMouseLeave">OnMouseLeave</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_UI_MouseCallback_OnMouseMove">OnMouseMove</a></td><td>
Called at the beginning of handling of a mouse move event in Rhino. If you don't want the default Rhino functionality to be run, then set Cancel to true on the passed in event args. Base class implementation of this function does nothing.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_UI_MouseCallback_OnMouseUp">OnMouseUp</a></td><td>
Called at the beginning of handling of a mouse up event in Rhino. If you don't want the default Rhino functionality to be run, then set Cancel to true on the passed in event args Base class implementation of this function does nothing</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#mousecallback-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_UI">Rhino.UI Namespace</a><br />