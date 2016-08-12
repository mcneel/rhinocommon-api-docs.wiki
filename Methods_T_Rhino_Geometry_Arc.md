# Arc Methods
 

The <a href="T_Rhino_Geometry_Arc">Arc</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_BoundingBox">BoundingBox</a></td><td>
Computes the 3D axis aligned bounding box for this arc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_ClosestParameter">ClosestParameter</a></td><td>
Gets parameter on the arc closest to a test point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_ClosestPoint">ClosestPoint</a></td><td>
Computes the point on an arc that is closest to a test point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_Equals_1">Equals(Object)</a></td><td>
Determines whether another object is an arc and has the same value as this arc.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_Equals">Equals(Arc)</a></td><td>
Determines whether another arc has the same value as this arc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_GetHashCode">GetHashCode</a></td><td>
Computes a hash code for the present arc.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_PointAt">PointAt</a></td><td>
Gets the point at the given arc parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_Reverse">Reverse</a></td><td>
Reverses the orientation of the arc. Changes the domain from [a,b] to [-b,-a].</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_TangentAt">TangentAt</a></td><td>
Gets the tangent at the given parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_ToNurbsCurve">ToNurbsCurve()</a></td><td>
Initializes a nurbs curve representation of this arc. This amounts to the same as calling NurbsCurve.CreateFromArc().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_ToNurbsCurve_1">ToNurbsCurve(Int32, Int32)</a></td><td>
Create a uniform non-ratonal cubic NURBS approximation of an arc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_Transform">Transform</a></td><td>
Transforms the arc using a Transformation matrix.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_Trim">Trim</a></td><td>
Sets arc's angle domain (in radians) as a subdomain of the circle.</td></tr></table>&nbsp;
<a href="#arc-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Arc">Arc Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />