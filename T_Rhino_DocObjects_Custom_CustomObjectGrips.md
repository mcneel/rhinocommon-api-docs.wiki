# CustomObjectGrips Class
 

\[Missing <summary> documentation for "T:Rhino.DocObjects.Custom.CustomObjectGrips"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.DocObjects.Custom.CustomObjectGrips<br />
**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public abstract class CustomObjectGrips : IDisposable
```

**VB**<br />
``` VB
Public MustInherit Class CustomObjectGrips
	Implements IDisposable
```

The CustomObjectGrips type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_Custom_CustomObjectGrips__ctor">CustomObjectGrips</a></td><td>
Initializes a new instance of the CustomObjectGrips class</td></tr></table>&nbsp;
<a href="#customobjectgrips-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_CustomObjectGrips_GripCount">GripCount</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_CustomObjectGrips_GripsMoved">GripsMoved</a></td><td>
If GripsMoved is true if some of the grips have ever been moved GripObject.NewLocation() sets GripsMoved=true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_CustomObjectGrips_NewLocation">NewLocation</a></td><td>
true if some of the grips have been moved. GripObject.NewLocation() sets NewLocation=true. Derived classes can set NewLocation to false after updating temporary display information.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_CustomObjectGrips_OwnerObject">OwnerObject</a></td><td>
Owner of the grips.</td></tr></table>&nbsp;
<a href="#customobjectgrips-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_Custom_CustomObjectGrips_AddGrip">AddGrip</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Custom_CustomObjectGrips_Dispose">Dispose()</a></td><td>
Releases all resources used by the CustomObjectGrips</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_Custom_CustomObjectGrips_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the CustomObjectGrips and optionally releases the managed resources</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_DocObjects_Custom_CustomObjectGrips_Dragging">Dragging</a></td><td>
Determines if grips are currently being dragged.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_Custom_CustomObjectGrips_Finalize">Finalize</a></td><td> (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Custom_CustomObjectGrips_Grip">Grip</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_Custom_CustomObjectGrips_NeighborGrip">NeighborGrip</a></td><td>
Get neighbors.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_Custom_CustomObjectGrips_NewGeometry">NewGeometry</a></td><td>
If the grips control just one object, then override NewGeometry(). When NewGeometry() is called, return new geometry calculated from the current grip locations. This happens once at the end of a grip drag.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_Custom_CustomObjectGrips_NurbsSurface">NurbsSurface</a></td><td>
If the grips control a NURBS surface, this returns a pointer to that surface. You can look at but you must NEVER change this surface.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_Custom_CustomObjectGrips_NurbsSurfaceGrip">NurbsSurfaceGrip</a></td><td>
If the grips are control points of a NURBS surface, then this gets the index of the grip that controls the (i,j)-th cv.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_Custom_CustomObjectGrips_OnDraw">OnDraw</a></td><td>
Draws the grips. In your implementation, override this if you need to draw dynamic elements and then call this base implementation to draw the grips themselves.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_Custom_CustomObjectGrips_OnReset">OnReset</a></td><td>
Resets location of all grips to original spots and cleans up stuff that was created by dynamic dragging. This is required when dragging is canceled or in the Copy command when grips are "copied". The override should clean up dynamic workspace stuff.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_Custom_CustomObjectGrips_OnResetMeshes">OnResetMeshes</a></td><td>
Just before Rhino turns off object grips, it calls this function. If grips have modified any display meshes, they must override this function and restore the meshes to their original states.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_Custom_CustomObjectGrips_OnUpdateMesh">OnUpdateMesh</a></td><td>
Just before Rhino shades an object with grips on, it calls this method to update the display meshes. Grips that modify surface or mesh objects must override this function and modify the display meshes here.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_DocObjects_Custom_CustomObjectGrips_RegisterGripsEnabler">RegisterGripsEnabler</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#customobjectgrips-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom Namespace</a><br />