# IntersectionEvent Class
 

Provides all the information for a single Curve Intersection event.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Geometry.Intersect.IntersectionEvent<br />
**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public class IntersectionEvent
```

**VB**<br />
``` VB
Public Class IntersectionEvent
```

The IntersectionEvent type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Intersect_IntersectionEvent__ctor">IntersectionEvent</a></td><td>
Initializes a new instance of the IntersectionEvent class</td></tr></table>&nbsp;
<a href="#intersectionevent-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Geometry_Intersect_IntersectionEvent_IsOverlap">IsOverlap</a></td><td>
All curve intersection events are either a single point or an overlap.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Intersect_IntersectionEvent_IsPoint">IsPoint</a></td><td>
All curve intersection events are either a single point or an overlap.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Intersect_IntersectionEvent_OverlapA">OverlapA</a></td><td>
Gets the interval on curve A where the overlap occurs. If the intersection type is not overlap, this value is meaningless.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Intersect_IntersectionEvent_OverlapB">OverlapB</a></td><td>
Gets the interval on curve B where the overlap occurs. If the intersection type is not overlap, this value is meaningless.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Intersect_IntersectionEvent_ParameterA">ParameterA</a></td><td>
Gets the parameter on Curve A where the intersection occured. If the intersection type is overlap, then this will return the start of the overlap region.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Intersect_IntersectionEvent_ParameterB">ParameterB</a></td><td>
Gets the parameter on Curve A where the intersection occured. If the intersection type is overlap, then this will return the start of the overlap region.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Intersect_IntersectionEvent_PointA">PointA</a></td><td>
Gets the point on Curve A where the intersection occured. If the intersection type is overlap, then this will return the start of the overlap region.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Intersect_IntersectionEvent_PointA2">PointA2</a></td><td>
Gets the end point of the overlap on Curve A. If the intersection type is not overlap, this value is meaningless.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Intersect_IntersectionEvent_PointB">PointB</a></td><td>
Gets the point on Curve B (or Surface B) where the intersection occured. If the intersection type is overlap, then this will return the start of the overlap region.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Intersect_IntersectionEvent_PointB2">PointB2</a></td><td>
Gets the end point of the overlap on Curve B (or Surface B). If the intersection type is not overlap, this value is meaningless.</td></tr></table>&nbsp;
<a href="#intersectionevent-class">Back to Top</a>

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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Intersect_IntersectionEvent_SurfaceOverlapParameter">SurfaceOverlapParameter</a></td><td>
If this instance records a Curve|Surface intersection event, <i>and</i> the intersection type if <b>overlap</b>, then use this function to get the U and V domains on the surface where the overlap occurs.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Intersect_IntersectionEvent_SurfacePointParameter">SurfacePointParameter</a></td><td>
If this instance records a Curve|Surface intersection event, <i>and</i> the intersection type is <b>point</b>, then use this function to get the U and V parameters on the surface where the intersection occurs.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#intersectionevent-class">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />