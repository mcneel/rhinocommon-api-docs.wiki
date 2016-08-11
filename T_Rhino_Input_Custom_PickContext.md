# PickContext Class
 

Utility for determining if objects are picked


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Input.Custom.PickContext<br />
**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class PickContext : IDisposable
```

**VB**<br />
``` VB
Public Class PickContext
	Implements IDisposable
```

The PickContext type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_PickContext__ctor">PickContext</a></td><td>
Initializes a new instance of the PickContext class</td></tr></table>&nbsp;
<a href="#pickcontext-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Input_Custom_PickContext_GetObjectUsed">GetObjectUsed</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Input_Custom_PickContext_PickGroupsEnabled">PickGroupsEnabled</a></td><td>
Thue if GroupObjects should be added to the pick list</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Input_Custom_PickContext_PickLine">PickLine</a></td><td>
pick chord starts on near clipping plane and ends on far clipping plane.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Input_Custom_PickContext_PickMode">PickMode</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Input_Custom_PickContext_PickStyle">PickStyle</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Input_Custom_PickContext_SubObjectSelectionEnabled">SubObjectSelectionEnabled</a></td><td>
True if the user had activated subobject selection</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Input_Custom_PickContext_View">View</a></td><td>
This view can be a model view or a page view. When view is a page view, then you need to distingish between the viewports MainViewport() and ActiveViewport(). When m_view is a model view, both MainViewport() and ActiveViewport() return the world view's viewport.</td></tr></table>&nbsp;
<a href="#pickcontext-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_PickContext_Dispose">Dispose()</a></td><td>
Releases all resources used by the PickContext</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Input_Custom_PickContext_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the PickContext and optionally releases the managed resources</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Input_Custom_PickContext_Finalize">Finalize</a></td><td> (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_PickContext_PickFrustumTest_1">PickFrustumTest(BoundingBox, Boolean)</a></td><td>
Fast test to check if a bounding box intersects a pick frustum.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_PickContext_PickFrustumTest_6">PickFrustumTest(Point3d, Double, Double)</a></td><td>
Utility for picking 3d point</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_PickContext_PickFrustumTest">PickFrustumTest(BezierCurve, Double, Double, Double)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_PickContext_PickFrustumTest_2">PickFrustumTest(Line, Double, Double, Double)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_PickContext_PickFrustumTest_5">PickFrustumTest(NurbsCurve, Double, Double, Double)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_PickContext_PickFrustumTest_7">PickFrustumTest(Point3d[], Int32, Double, Double)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_PickContext_PickFrustumTest_8">PickFrustumTest(PointCloud, Int32, Double, Double)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_PickContext_PickFrustumTest_4">PickFrustumTest(Mesh, PickContext.MeshPickStyle, Point3d, Double, Double, PickContext.MeshHitFlag, Int32)</a></td><td>
Utility for picking meshes</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_PickContext_PickFrustumTest_3">PickFrustumTest(Mesh, PickContext.MeshPickStyle, Point3d, Point2d, Point2d, Double, Double, PickContext.MeshHitFlag, Int32)</a></td><td>
Utility for picking meshes</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_PickContext_PickMeshTopologyVertices">PickMeshTopologyVertices</a></td><td>
Utility for picking mesh vertices</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_PickContext_SetPickTransform">SetPickTransform</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_PickContext_UpdateClippingPlanes">UpdateClippingPlanes</a></td><td>
Updates the clipping plane information in pick region. The SetClippingPlanes and View fields must be called before calling UpdateClippingPlanes().</td></tr></table>&nbsp;
<a href="#pickcontext-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />