# Point3d Methods
 

The <a href="T_Rhino_Geometry_Point3d">Point3d</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_Add">Add(Point3d, Point3d)</a></td><td>
Sums two <a href="T_Rhino_Geometry_Point3d">Point3d</a> instances. 
(Provided for languages that do not support operator overloading. You can use the + operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_Add_1">Add(Point3d, Vector3d)</a></td><td>
Sums up a point and a vector, and returns a new point. 
(Provided for languages that do not support operator overloading. You can use the + operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_Add_2">Add(Point3d, Vector3f)</a></td><td>
Sums up a point and a vector, and returns a new point. 
(Provided for languages that do not support operator overloading. You can use the + operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_Add_3">Add(Vector3d, Point3d)</a></td><td>
Sums up a point and a vector, and returns a new point. 
(Provided for languages that do not support operator overloading. You can use the + operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_ArePointsCoplanar">ArePointsCoplanar</a></td><td>
Determines whether a set of points is coplanar within a given tolerance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3d_CompareTo">CompareTo</a></td><td>
Compares this <a href="T_Rhino_Geometry_Point3d">Point3d</a> with another <a href="T_Rhino_Geometry_Point3d">Point3d</a>. 
Component evaluation priority is first X, then Y, then Z.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_CullDuplicates">CullDuplicates</a></td><td>
Removes duplicates in the supplied set of points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Point3d_DistanceTo">DistanceTo</a></td><td>
Computes the distance between two points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3d_DistanceToSquared">DistanceToSquared</a></td><td>
Computes the square of the distance between two points. 
This method is usually largely faster than DistanceTo().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_Divide">Divide</a></td><td>
Divides a <a href="T_Rhino_Geometry_Point3d">Point3d</a> by a number. 
(Provided for languages that do not support operator overloading. You can use the / operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3d_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3d_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is a <a href="T_Rhino_Geometry_Point3d">Point3d</a> and has the same values as the present point.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3d_Equals">Equals(Point3d)</a></td><td>
Determines whether the specified <a href="T_Rhino_Geometry_Point3d">Point3d</a> has the same values as the present point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_FromPoint3f">FromPoint3f</a></td><td>
Converts a single-precision point in a double-precision point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3d_GetHashCode">GetHashCode</a></td><td>
Computes a hash code for the present point.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3d_Interpolate">Interpolate</a></td><td>
Interpolate between two points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_Multiply_1">Multiply(Double, Point3d)</a></td><td>
Multiplies a <a href="T_Rhino_Geometry_Point3d">Point3d</a> by a number. 
(Provided for languages that do not support operator overloading. You can use the * operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_Multiply">Multiply(Point3d, Double)</a></td><td>
Multiplies a <a href="T_Rhino_Geometry_Point3d">Point3d</a> by a number. 
(Provided for languages that do not support operator overloading. You can use the * operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_SortAndCullPointList">SortAndCullPointList</a></td><td>
Orders a set of points so they will be connected in a "reasonable polyline" order. 
Also, removes points from the list if their common distance exceeds a specified threshold.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_Subtract">Subtract(Point3d, Point3d)</a></td><td>
Subtracts a point from another point. 
(Provided for languages that do not support operator overloading. You can use the - operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_Subtract_1">Subtract(Point3d, Vector3d)</a></td><td>
Subtracts a vector from a point. 
(Provided for languages that do not support operator overloading. You can use the - operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3d_ToString">ToString</a></td><td>
Constructs the string representation for the current point.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Point3d_Transform">Transform</a></td><td>
Transforms the present point in place. The transformation matrix acts on the left of the point. i.e., 
result = transformation*point</td></tr></table>&nbsp;
<a href="#point3d-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Point3d">Point3d Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />