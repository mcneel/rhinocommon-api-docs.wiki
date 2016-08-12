# BoundingBox Methods
 

The <a href="T_Rhino_Geometry_BoundingBox">BoundingBox</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BoundingBox_ClosestPoint">ClosestPoint(Point3d)</a></td><td>
Finds the closest point on or in the boundingbox.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BoundingBox_ClosestPoint_1">ClosestPoint(Point3d, Boolean)</a></td><td>
Finds the closest point on or in the boundingbox.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BoundingBox_Contains">Contains(BoundingBox)</a></td><td>
Determines whether this boundingbox contains another boundingbox. 
This is the same as calling Contains(box,false).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BoundingBox_Contains_2">Contains(Point3d)</a></td><td>
Tests a point for boundingbox inclusion. This is the same as calling Contains(point, false)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BoundingBox_Contains_1">Contains(BoundingBox, Boolean)</a></td><td>
Determines whether this boundingbox contains another boundingbox. 
The user can choose how to treat boundingboxes with coincidents surfaces.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BoundingBox_Contains_3">Contains(Point3d, Boolean)</a></td><td>
Tests a point for BoundingBox inclusion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BoundingBox_Corner">Corner</a></td><td>
Gets one of the eight corners of the box.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">Equals</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BoundingBox_FurthestPoint">FurthestPoint</a></td><td>
Finds the furthest point on the Box.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_BoundingBox_GetCorners">GetCorners</a></td><td>
Gets an array filled with the 8 corner points of this box. 
See remarks for the return order.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BoundingBox_GetEdges">GetEdges</a></td><td>
Gets an array of the 12 edges of this box.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BoundingBox_Inflate">Inflate(Double)</a></td><td>
Inflates the box with equal amounts in all directions. Inflating with negative amounts may result in decreasing boxes. 
Invalid boxes can not be inflated.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BoundingBox_Inflate_1">Inflate(Double, Double, Double)</a></td><td>
Inflate the box with custom amounts in all directions. Inflating with negative amounts may result in decreasing boxes. 
InValid boxes can not be inflated.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_BoundingBox_Intersection">Intersection</a></td><td>
Computes the intersection of two bounding boxes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_BoundingBox_IsDegenerate">IsDegenerate</a></td><td>
Determines whether a bounding box is degenerate (flat) in one or more directions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BoundingBox_MakeValid">MakeValid</a></td><td>
Ensures that the box is defined in an increasing fashion along X, Y and Z axes. If the Min or Max points are unset, this function will not change the box.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BoundingBox_PointAt">PointAt</a></td><td>
Evaluates the boundingbox with normalized parameters. 
The box has idealized side length of 1x1x1.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_BoundingBox_ToBrep">ToBrep</a></td><td>
Constructs a <a href="T_Rhino_Geometry_Brep">Brep</a> representation of this boundingbox.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BoundingBox_ToString">ToString</a></td><td>
Constructs the string representation of this aligned boundingbox.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BoundingBox_Transform">Transform</a></td><td>
Updates this boundingbox to be the smallest axis aligned boundingbox that contains the transformed result of its 8 original corner points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BoundingBox_Union">Union(BoundingBox)</a></td><td>
Updates this BoundingBox to represent the union of itself and another box.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_BoundingBox_Union_3">Union(Point3d)</a></td><td>
Updates this BoundingBox to represent the union of itself and a point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_BoundingBox_Union_1">Union(BoundingBox, BoundingBox)</a></td><td>
Returns a new BoundingBox that represents the union of boxes a and b.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_BoundingBox_Union_2">Union(BoundingBox, Point3d)</a></td><td>
Returns a new BoundingBox that represents the union of a bounding box and a point.</td></tr></table>&nbsp;
<a href="#boundingbox-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_BoundingBox">BoundingBox Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />