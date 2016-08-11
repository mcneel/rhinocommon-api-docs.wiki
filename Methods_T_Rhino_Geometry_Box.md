# Box Methods
 

The <a href="T_Rhino_Geometry_Box">Box</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_ClosestPoint">ClosestPoint</a></td><td>
Finds the closest point on or in the Box. The box should be Valid for this to work.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_Contains">Contains(BoundingBox)</a></td><td>
Test a boundingbox for Box inclusion. This is the same as calling Contains(box,false)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_Contains_2">Contains(Box)</a></td><td>
Test a box for Box inclusion. This is the same as calling Contains(box,false)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_Contains_4">Contains(Point3d)</a></td><td>
Determines whether a point is included in this box. This is the same as calling Contains(point,false)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_Contains_1">Contains(BoundingBox, Boolean)</a></td><td>
Test a boundingbox for Box inclusion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_Contains_3">Contains(Box, Boolean)</a></td><td>
Test a box for Box inclusion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_Contains_5">Contains(Point3d, Boolean)</a></td><td>
Determines whether a point is included in this box.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">Equals</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_FurthestPoint">FurthestPoint</a></td><td>
Finds the furthest point on the Box. The Box should be Valid for this to work properly.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_GetCorners">GetCorners</a></td><td>
Gets an array of the 8 corner points of this box.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_Inflate">Inflate(Double)</a></td><td>
Inflates the box by a given offset in each direction. Inflating with negative amounts may result in decreasing boxes. InValid boxes cannot be inflated.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_Inflate_1">Inflate(Double, Double, Double)</a></td><td>
Inflates the box by a given offset in each direction. Inflating with negative amounts may result in decreasing boxes. InValid boxes cannot be inflated.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_MakeValid">MakeValid</a></td><td>
Attempts to make the Box valid. This is not always possible.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_PointAt">PointAt</a></td><td>
Evaluates the box volume at the given unitized parameters. 
The box has idealized side length of 1x1x1.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_RepositionBasePlane">RepositionBasePlane</a></td><td>
Repositions the origin of the Base plane for this box without affecting the physical dimensions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_ToBrep">ToBrep</a></td><td>
Constructs a brep representation of this box.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_Transform">Transform</a></td><td>
Transforms this Box using a Transformation matrix. If the Transform does not preserve Similarity, the dimensions of the resulting box cannot be trusted.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_Union">Union</a></td><td>
Constructs a union between this Box and the given point. This grows the box in directions so it contains the point.</td></tr></table>&nbsp;
<a href="#box-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Box">Box Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />