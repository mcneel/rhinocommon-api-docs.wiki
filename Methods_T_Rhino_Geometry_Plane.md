# Plane Methods
 

The <a href="T_Rhino_Geometry_Plane">Plane</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Plane_ClosestParameter">ClosestParameter</a></td><td>
Gets the parameters of the point on the plane closest to a test point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_ClosestPoint">ClosestPoint</a></td><td>
Gets the point on the plane closest to a test point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Plane_DistanceTo_1">DistanceTo(Point3d)</a></td><td>
Returns the signed distance from testPoint to its projection onto this plane. If the point is below the plane, a negative distance is returned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_DistanceTo">DistanceTo(BoundingBox, Double, Double)</a></td><td>
Returns the signed minimum and maximum distances from bbox to this plane.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_Equals_1">Equals(Object)</a></td><td>
Determines if an object is a plane and has the same components as this plane.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_Equals">Equals(Plane)</a></td><td>
Determines if another plane has the same components as this plane.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_ExtendThroughBox">ExtendThroughBox(BoundingBox, Interval, Interval)</a></td><td>
Extends this plane through a bounding box.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_ExtendThroughBox_1">ExtendThroughBox(Box, Interval, Interval)</a></td><td>
Extend this plane through a Box.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Plane_FitPlaneToPoints">FitPlaneToPoints(IEnumerable(Point3d), Plane)</a></td><td>
Fit a plane through a collection of points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Plane_FitPlaneToPoints_1">FitPlaneToPoints(IEnumerable(Point3d), Plane, Double)</a></td><td>
Fit a plane through a collection of points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_Flip">Flip</a></td><td>
Flip this plane by swapping out the X and Y axes and inverting the Z axis.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_GetHashCode">GetHashCode</a></td><td>
Gets a non-unique hashing code for this entity.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_GetPlaneEquation">GetPlaneEquation</a></td><td>
Gets the plane equation for this plane in the format of Ax+By+Cz+D=0.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_PointAt">PointAt(Double, Double)</a></td><td>
Evaluate a point on the plane.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_PointAt_1">PointAt(Double, Double, Double)</a></td><td>
Evaluate a point on the plane.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_RemapToPlaneSpace">RemapToPlaneSpace</a></td><td>
Convert a point from World space coordinates into Plane space coordinates.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_Rotate">Rotate(Double, Vector3d)</a></td><td>
Rotate the plane about its origin point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_Rotate_1">Rotate(Double, Vector3d, Point3d)</a></td><td>
Rotate the plane about a custom anchor point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_Rotate_2">Rotate(Double, Double, Vector3d)</a></td><td>
Rotate the plane about its origin point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_Rotate_3">Rotate(Double, Double, Vector3d, Point3d)</a></td><td>
Rotate the plane about a custom anchor point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_ToString">ToString</a></td><td>
Constructs the string representation of this plane.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_Transform">Transform</a></td><td>
Transform the plane with a Transformation matrix.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_Translate">Translate</a></td><td>
Translate (move) the plane along a vector.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_UpdateEquation">UpdateEquation</a></td><td>
Update Equations</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_ValueAt">ValueAt</a></td><td>
Get the value of the plane equation at the point.</td></tr></table>&nbsp;
<a href="#plane-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Plane">Plane Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />