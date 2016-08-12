# Line Methods
 

The <a href="T_Rhino_Geometry_Line">Line</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Line_ClosestParameter">ClosestParameter</a></td><td>
Finds the parameter on the infinite line segment that is closest to a test point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Line_ClosestPoint">ClosestPoint</a></td><td>
Finds the point on the (in)finite line segment that is closest to a test point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Line_DistanceTo">DistanceTo</a></td><td>
Compute the shortest distance between this line segment and a test point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Line_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Line_Equals_1">Equals(Object)</a></td><td>
Determines whether an object is a line that has the same value as this line.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Line_Equals">Equals(Line)</a></td><td>
Determines whether a line has the same value as this line.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Line_Extend">Extend</a></td><td>
Extend the line by custom distances on both sides.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Line_ExtendThroughBox">ExtendThroughBox(BoundingBox)</a></td><td>
Ensure the line extends all the way through a box. Note, this does not result in the shortest possible line that overlaps the box.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Line_ExtendThroughBox_2">ExtendThroughBox(Box)</a></td><td>
Ensure the line extends all the way through a box. Note, this does not result in the shortest possible line that overlaps the box.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Line_ExtendThroughBox_1">ExtendThroughBox(BoundingBox, Double)</a></td><td>
Ensure the line extends all the way through a box. Note, this does not result in the shortest possible line that overlaps the box.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Line_ExtendThroughBox_3">ExtendThroughBox(Box, Double)</a></td><td>
Ensure the line extends all the way through a box. Note, this does not result in the shortest possible line that overlaps the box.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Line_Flip">Flip</a></td><td>
Flip the endpoints of the line segment.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Line_GetHashCode">GetHashCode</a></td><td>
Computes a hash number that represents this line.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Line_MaximumDistanceTo">MaximumDistanceTo(Line)</a></td><td>
Finds the largest distance between this line as a finite segment and another finite segment.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Line_MaximumDistanceTo_1">MaximumDistanceTo(Point3d)</a></td><td>
Finds the largest distance between this line as a finite segment and a test point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Line_MinimumDistanceTo">MinimumDistanceTo(Line)</a></td><td>
Finds the shortest distance between this line as a finite segment and another finite segment.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Line_MinimumDistanceTo_1">MinimumDistanceTo(Point3d)</a></td><td>
Finds the shortest distance between this line as a finite segment and a test point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Line_PointAt">PointAt</a></td><td>
Evaluates the line at the specified parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Line_PointAtLength">PointAtLength</a></td><td>
Computes a point located at a specific metric distance from the line origin (<a href="P_Rhino_Geometry_Line_From">From</a>). 
If line start and end coincide, then the start point is always returned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Line_ToNurbsCurve">ToNurbsCurve</a></td><td>
Constructs a nurbs curve representation of this line. This amounts to the same as calling NurbsCurve.CreateFromLine().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Line_ToString">ToString</a></td><td>
Contructs the string representation of this line, in the form "From,To".
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Line_Transform">Transform</a></td><td>
Transform the line using a Transformation matrix.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Line_TryCreateBetweenCurves">TryCreateBetweenCurves</a></td><td>
Creates a line segment between a pair of curves such that the line segment is either tangent or perpendicular to each of the curves.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Line_TryFitLineToPoints">TryFitLineToPoints</a></td><td>
Attempt to fit a line through a set of points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Line_TryGetPlane">TryGetPlane</a></td><td>
Gets a plane that contains the line. The origin of the plane is at the start of the line. If possible, a plane parallel to the world xy, yz, or zx plane is returned.</td></tr></table>&nbsp;
<a href="#line-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Line">Line Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />