# ViewportInfo Class
 

Represents a viewing frustum.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.DocObjects.ViewportInfo<br />
**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public sealed class ViewportInfo : IDisposable, 
	ISerializable
```

**VB**<br />
``` VB
<SerializableAttribute>
Public NotInheritable Class ViewportInfo
	Implements IDisposable, ISerializable
```

The ViewportInfo type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo__ctor">ViewportInfo()</a></td><td>
Initializes a new instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo__ctor_1">ViewportInfo(RhinoViewport)</a></td><td>
Copies all of the ViewportInfo data from an existing RhinoViewport.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo__ctor_2">ViewportInfo(ViewportInfo)</a></td><td>
Initializes a new instance by copying values from another instance.</td></tr></table>&nbsp;
<a href="#viewportinfo-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_Camera35mmLensLength">Camera35mmLensLength</a></td><td>
This property assumes the camera is horizontal and crop the film rather than the image when the aspect of the frustum is not 36/24. (35mm film is 36mm wide and 24mm high.) Setting preserves camera location, changes the frustum, but maintains the frustum's aspect.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_CameraAngle">CameraAngle</a></td><td>
Gets or sets the 1/2 smallest angle. See <a href="M_Rhino_DocObjects_ViewportInfo_GetCameraAngles">GetCameraAngles(Double, Double, Double)</a> for more information.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_CameraDirection">CameraDirection</a></td><td>
Gets the direction that the camera faces.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_CameraLocation">CameraLocation</a></td><td>
Gets the camera location (position) point.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_CameraUp">CameraUp</a></td><td>
Gets the camera up vector.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_CameraX">CameraX</a></td><td>
Gets the unit "to the right" vector.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_CameraY">CameraY</a></td><td>
Gets the unit "up" vector.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_CameraZ">CameraZ</a></td><td>
Gets the unit vector in -CameraDirection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_FrustumAspect">FrustumAspect</a></td><td>
Setting FrustumAspect changes the larger of the frustum's width/height so that the resulting value of width/height matches the requested aspect. The camera angle is not changed. If you change the shape of the view port with a call SetScreenPort(), then you generally want to call SetFrustumAspect() with the value returned by GetScreenPortAspect().</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_FrustumBottom">FrustumBottom</a></td><td>
Gets the frustum bottom value. This is -top if the frustum has a horizontal symmetry axis. 
This number is usually negative.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_FrustumBottomPlane">FrustumBottomPlane</a></td><td>
Gets the frustum bottom plane that separates visibile from off-screen.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_FrustumCenter">FrustumCenter</a></td><td>
Gets the frustum center point.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_FrustumFar">FrustumFar</a></td><td>
Gets the frustum far-cutting value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_FrustumFarPlane">FrustumFarPlane</a></td><td>
Gets far clipping plane if camera and frustum are valid. The plane's frame is the same as the camera's frame. The origin is located at the intersection of the camera direction ray and the far clipping plane. The plane's normal points into the frustum towards the camera location.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_FrustumHeight">FrustumHeight</a></td><td>
Gets the frustum height. This is <a href="P_Rhino_DocObjects_ViewportInfo_FrustumTop">FrustumTop</a> - <a href="P_Rhino_DocObjects_ViewportInfo_FrustumBottom">FrustumBottom</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_FrustumLeft">FrustumLeft</a></td><td>
Gets the frustum left value. This is -right if the frustum has a vertical symmetry axis. 
This number is usually negative.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_FrustumLeftPlane">FrustumLeftPlane</a></td><td>
Gets the frustum left plane that separates visibile from off-screen.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_FrustumMaximumDiameter">FrustumMaximumDiameter</a></td><td>
Gets the frustum maximum diameter, or the maximum between <a href="P_Rhino_DocObjects_ViewportInfo_FrustumWidth">FrustumWidth</a> and <a href="P_Rhino_DocObjects_ViewportInfo_FrustumHeight">FrustumHeight</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_FrustumMinimumDiameter">FrustumMinimumDiameter</a></td><td>
Gets the frustum minimum diameter, or the minimum between <a href="P_Rhino_DocObjects_ViewportInfo_FrustumWidth">FrustumWidth</a> and <a href="P_Rhino_DocObjects_ViewportInfo_FrustumHeight">FrustumHeight</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_FrustumNear">FrustumNear</a></td><td>
Gets the frustum near-cutting value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_FrustumNearPlane">FrustumNearPlane</a></td><td>
Gets near clipping plane if camera and frustum are valid. The plane's frame is the same as the camera's frame. The origin is located at the intersection of the camera direction ray and the near clipping plane. The plane's normal points out of the frustum towards the camera location.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_FrustumRight">FrustumRight</a></td><td>
Gets the frustum right value. This is -left if the frustum has a vertical symmetry axis. 
This number is usually positive.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_FrustumRightPlane">FrustumRightPlane</a></td><td>
Gets the frustum right plane that separates visibile from off-screen.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_FrustumTop">FrustumTop</a></td><td>
Gets the frustum top value. This is -bottom if the frustum has a horizontal symmetry axis. 
This number is usually positive.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_FrustumTopPlane">FrustumTopPlane</a></td><td>
Gets the frustum top plane that separates visibile from off-screen.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_FrustumWidth">FrustumWidth</a></td><td>
Gets the frustum width. This is <a href="P_Rhino_DocObjects_ViewportInfo_FrustumRight">FrustumRight</a> - <a href="P_Rhino_DocObjects_ViewportInfo_FrustumLeft">FrustumLeft</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_Id">Id</a></td><td>
Sets the viewport's id to the value used to uniquely identify this viewport. There is no approved way to change the viewport id once it is set in order to maintain consistency across multiple viewports and those routines that manage them.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_IsCameraDirectionLocked">IsCameraDirectionLocked</a></td><td>
Gets or sets a value that indicates whether the direction that the camera faces is unmodifiable.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_IsCameraLocationLocked">IsCameraLocationLocked</a></td><td>
Gets or sets a value that indicates whether the camera location is unmodifiable.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_IsCameraUpLocked">IsCameraUpLocked</a></td><td>
Gets or sets a value that indicates whether the camera up vector is unmodifiable.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_IsFrustumLeftRightSymmetric">IsFrustumLeftRightSymmetric</a></td><td>
Gets or sets a value that indicates whether the camera frustum has a vertical symmetry axis.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_IsFrustumTopBottomSymmetric">IsFrustumTopBottomSymmetric</a></td><td>
Gets or sets a value that indicates whether the camera frustum has a horizontal symmetry axis.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_IsParallelProjection">IsParallelProjection</a></td><td>
Get or set whether this projection is parallel.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_IsPerspectiveProjection">IsPerspectiveProjection</a></td><td>
Get or set whether this projection is perspective.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_IsTwoPointPerspectiveProjection">IsTwoPointPerspectiveProjection</a></td><td>
Gets a value that indicates whether this projection is a two-point perspective.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_IsValid">IsValid</a></td><td>
Gets a value that indicates whether this complete object is valid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_IsValidCamera">IsValidCamera</a></td><td>
Gets a value that indicates whether the camera is valid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_IsValidFrustum">IsValidFrustum</a></td><td>
Gets a value that indicates whether the frustum is valid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_ScreenPortAspect">ScreenPortAspect</a></td><td>
Gets the sceen aspect ratio. 
This is width / height.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_TargetPoint">TargetPoint</a></td><td>
The current value of the target point. This point does not play a role in the view projection calculations. It can be used as a fixed point when changing the camera so the visible regions of the before and after frustums both contain the region of interest. The default constructor sets this point on ON_3dPoint::UnsetPoint. You must explicitly call one SetTargetPoint() functions to set the target point.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_ViewportInfo_ViewScale">ViewScale</a></td><td>
Applies scaling factors to parallel projection clipping coordinates by setting the m_clip_mod transformation. If you want to compress the view projection across the viewing plane, then set x = 0.5, y = 1.0, and z = 1.0.</td></tr></table>&nbsp;
<a href="#viewportinfo-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_ChangeToParallelProjection">ChangeToParallelProjection</a></td><td>
Use this function to change projections of valid viewports from parallel to perspective. It will make common additional adjustments to the frustum and camera location so the resulting views are similar. The camera direction and target point are not be changed. If the current projection is parallel and symmetricFrustum, FrustumIsLeftRightSymmetric() and FrustumIsTopBottomSymmetric() are all equal, then no changes are made and true is returned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_ChangeToPerspectiveProjection">ChangeToPerspectiveProjection</a></td><td>
Use this function to change projections of valid viewports from parallel to perspective. It will make common additional adjustments to the frustum and camera location so the resulting views are similar. The camera direction and target point are not changed. If the current projection is perspective and symmetricFrustum, IsFrustumIsLeftRightSymmetric, and IsFrustumIsTopBottomSymmetric are all equal, then no changes are made and true is returned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_ChangeToSymmetricFrustum">ChangeToSymmetricFrustum</a></td><td>
If needed, adjusts the current frustum so it has the specified symmetries and adjust the camera location so the target plane remains visible.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_ChangeToTwoPointPerspectiveProjection">ChangeToTwoPointPerspectiveProjection</a></td><td>
Changes projections of valid viewports to a two point perspective. It will make common additional adjustments to the frustum and camera location and direction so the resulting views are similar. If the current projection is perspective and IsFrustumIsLeftRightSymmetric is true and IsFrustumIsTopBottomSymmetric is false, then no changes are made and true is returned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_Dispose">Dispose</a></td><td>
Actively reclaims unmanaged resources that this instance uses.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_DollyCamera">DollyCamera</a></td><td>
DollyCamera() does not update the frustum's clipping planes. To update the frustum's clipping planes call DollyFrustum(d) with d = dollyVector o cameraFrameZ. To convert screen locations into a dolly vector, use GetDollyCameraVector(). Does not update frustum. To update frustum use DollyFrustum(d) with d = dollyVector o cameraFrameZ.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_DollyExtents">DollyExtents(BoundingBox, Double)</a></td><td>
Dolly the camera location and so that the view frustum contains all of the document objects that can be seen in view. If the projection is perspective, the camera angle is not changed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_DollyExtents_1">DollyExtents(IEnumerable(GeometryBase), Double)</a></td><td>
Dolly the camera location and so that the view frustum contains all of the document objects that can be seen in view. If the projection is perspective, the camera angle is not changed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_DollyFrustum">DollyFrustum</a></td><td>
Moves the frustum clipping planes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_Extents">Extents(Double, BoundingBox)</a></td><td>
Extends this viewport view to include a bounding box. 
Use Extents() as a quick way to set a viewport to so that bounding volume is inside of a viewports frustrum. The view angle is used to determine the position of the camera.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_Extents_1">Extents(Double, Sphere)</a></td><td>
Extends this viewport view to include a sphere. 
Use Extents() as a quick way to set a viewport to so that bounding volume is inside of a viewports frustrum. The view angle is used to determine the position of the camera.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_FrustumCenterPoint">FrustumCenterPoint</a></td><td>
Return a point on the central axis of the view frustum. This point is a good choice for a general purpose target point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_GetBoundingBoxDepth">GetBoundingBoxDepth</a></td><td>
Gets near and far clipping distances of a bounding box. This function ignores the current value of the viewport's near and far settings. If the viewport is a perspective projection, the it intersects the semi infinite frustum volume with the bounding box and returns the near and far distances of the intersection. If the viewport is a parallel projection, it instersects the infinte view region with the bounding box and returns the near and far distances of the projection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_GetCameraAngles">GetCameraAngles</a></td><td>
Gets the field of view angles.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_GetCameraFrame">GetCameraFrame</a></td><td>
Gets location and vectors of this camera.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_GetDollyCameraVector">GetDollyCameraVector(Point, Point, Double)</a></td><td>
Gets a world coordinate dolly vector that can be passed to DollyCamera().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_GetDollyCameraVector_1">GetDollyCameraVector(Int32, Int32, Int32, Int32, Double)</a></td><td>
Gets a world coordinate dolly vector that can be passed to DollyCamera().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_GetFarPlaneCorners">GetFarPlaneCorners</a></td><td>
Gets the corners of far clipping plane rectangle. 4 points are returned in the order of bottom left, bottom right, top left, top right.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_GetFrustum">GetFrustum</a></td><td>
Gets the view frustum.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_GetFrustumLine_1">GetFrustumLine(Point)</a></td><td>
Gets the world coordinate line in the view frustum that projects to a point on the screen.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_GetFrustumLine_2">GetFrustumLine(PointF)</a></td><td>
Gets the world coordinate line in the view frustum that projects to a point on the screen.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_GetFrustumLine">GetFrustumLine(Double, Double)</a></td><td>
Gets the world coordinate line in the view frustum that projects to a point on the screen.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_GetNearPlaneCorners">GetNearPlaneCorners</a></td><td>
Gets the corners of near clipping plane rectangle. 4 points are returned in the order of bottom left, bottom right, top left, top right.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_GetObjectData">GetObjectData</a></td><td>
Populates a System.Runtime.Serialization.SerializationInfo with the data needed to serialize the target object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_GetPointDepth">GetPointDepth</a></td><td>
Gets the clipping distance of a point. This function ignores the current value of the viewport's near and far settings. If the viewport is a perspective projection, then it intersects the semi infinite frustum volume with the bounding box and returns the near and far distances of the intersection. If the viewport is a parallel projection, it instersects the infinte view region with the bounding box and returns the near and far distances of the projection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_GetScreenPort">GetScreenPort()</a></td><td>
Gets the location of viewport in pixels. See documentation for <a href="M_Rhino_DocObjects_ViewportInfo_SetScreenPort_2">SetScreenPort</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_GetScreenPort_1">GetScreenPort(Int32, Int32)</a></td><td>
Gets the location of viewport in pixels. 
See value meanings in <a href="M_Rhino_DocObjects_ViewportInfo_SetScreenPort_2">SetScreenPort</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_GetSphereDepth">GetSphereDepth</a></td><td>
Gets near and far clipping distances of a bounding sphere.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_GetWorldToScreenScale">GetWorldToScreenScale</a></td><td>
Gets the scale factor from point in frustum to screen scale.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_GetXform">GetXform</a></td><td>
Computes a transform from a coordinate system to another.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_SetCameraDirection">SetCameraDirection</a></td><td>
Sets the direction that the camera faces.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_SetCameraLocation">SetCameraLocation</a></td><td>
Sets the camera location (position) point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_SetCameraUp">SetCameraUp</a></td><td>
Sets the camera up vector.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_SetFrustum">SetFrustum</a></td><td>
Sets the view frustum. If FrustumSymmetryIsLocked() is true and left != -right or bottom != -top, then they will be adjusted so the resulting frustum is symmetric.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_SetFrustumNearFar">SetFrustumNearFar(BoundingBox)</a></td><td>
Sets the frustum near and far using a bounding box.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_SetFrustumNearFar_2">SetFrustumNearFar(Double, Double)</a></td><td>
Sets the frustum near and far distances using two values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_SetFrustumNearFar_1">SetFrustumNearFar(Point3d, Double)</a></td><td>
Sets the frustum near and far using a center point and radius.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_SetFrustumNearFar_3">SetFrustumNearFar(Double, Double, Double, Double, Double)</a></td><td>
Sets near and far clipping distance subject to constraints.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_SetScreenPort">SetScreenPort(Rectangle)</a></td><td>
Gets the location of viewport in pixels. 
See value meanings in <a href="M_Rhino_DocObjects_ViewportInfo_SetScreenPort_2">SetScreenPort</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_SetScreenPort_1">SetScreenPort(Rectangle, Int32, Int32)</a></td><td>
Gets the location of viewport in pixels. 
See value meanings in <a href="M_Rhino_DocObjects_ViewportInfo_SetScreenPort_2">SetScreenPort</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_SetScreenPort_2">SetScreenPort(Int32, Int32, Int32, Int32, Int32, Int32)</a></td><td>
Location of viewport in pixels. These are provided so you can set the port you are using and get the appropriate transformations to and from screen space. // For a Windows window / int width = width of window client area in pixels; / int height = height of window client area in pixels; / port_left = 0; / port_right = width; / port_top = 0; / port_bottom = height; / port_near = 0; / port_far = 1; / SetScreenPort( port_left, port_right, / port_bottom, port_top, / port_near, port_far );</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_TargetDistance">TargetDistance</a></td><td>
Gets the distance from the target point to the camera plane. Note that if the frustum is not symmetric, then this distance is shorter than the distance from the target to the camera location.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_UnlockCamera">UnlockCamera</a></td><td>
Unlocks the camera vectors and location.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_UnlockFrustumSymmetry">UnlockFrustumSymmetry</a></td><td>
Unlocks frustum horizontal and vertical symmetries.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_ZoomToScreenRect">ZoomToScreenRect(Rectangle)</a></td><td>
Zooms to a screen zone. 
View changing from screen input points. Handy for using a mouse to manipulate a view. ZoomToScreenRect() may change camera and frustum settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_ZoomToScreenRect_1">ZoomToScreenRect(Int32, Int32, Int32, Int32)</a></td><td>
Zooms to a screen zone. 
View changing from screen input points. Handy for using a mouse to manipulate a view. ZoomToScreenRect() may change camera and frustum settings.</td></tr></table>&nbsp;
<a href="#viewportinfo-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />