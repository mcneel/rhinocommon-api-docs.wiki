# IntersectionEvent Properties
 

The <a href="T_Rhino_Geometry_Intersect_IntersectionEvent">IntersectionEvent</a> type exposes the following members.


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
<a href="#intersectionevent-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Intersect_IntersectionEvent">IntersectionEvent Class</a><br /><a href="N_Rhino_Geometry_Intersect">Rhino.Geometry.Intersect Namespace</a><br />