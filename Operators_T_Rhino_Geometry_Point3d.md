# Point3d Operators and Type Conversions
 

The <a href="T_Rhino_Geometry_Point3d">Point3d</a> type exposes the following members.


## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Addition">Addition(Point3d, Point3d)</a></td><td>
Sums two <a href="T_Rhino_Geometry_Point3d">Point3d</a> instances.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Addition_1">Addition(Point3d, Vector3d)</a></td><td>
Sums up a point and a vector, and returns a new point.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Addition_2">Addition(Point3d, Vector3f)</a></td><td>
Sums up a point and a vector, and returns a new point.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Addition_3">Addition(Vector3d, Point3d)</a></td><td>
Sums up a point and a vector, and returns a new point.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Division">Division</a></td><td>
Divides a <a href="T_Rhino_Geometry_Point3d">Point3d</a> by a number.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Equality">Equality</a></td><td>
Determines whether two Point3d have equal values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Explicit">Explicit(Point3d to Vector3d)</a></td><td>
Converts a point in a vector, needing casting.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Explicit_1">Explicit(Vector3d to Point3d)</a></td><td>
Converts a vector in a point, needing casting.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_GreaterThan">GreaterThan</a></td><td>
Determines whether the first specified point comes after (has superior sorting value than) the second point. 
Coordinates evaluation priority is first X, then Y, then Z.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_GreaterThanOrEqual">GreaterThanOrEqual</a></td><td>
Determines whether the first specified point comes after (has superior sorting value than) the second point, or it is equal to it. 
Coordinates evaluation priority is first X, then Y, then Z.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Implicit">Implicit(Point3d to ControlPoint)</a></td><td>
Converts a point in a control point, without needing casting.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Implicit_1">Implicit(Point3f to Point3d)</a></td><td>
Converts a single-precision point in a double-precision point, without needing casting.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Inequality">Inequality</a></td><td>
Determines whether two Point3d have different values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_LessThan">LessThan</a></td><td>
Determines whether the first specified point comes before (has inferior sorting value than) the second point. 
Coordinates evaluation priority is first X, then Y, then Z.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_LessThanOrEqual">LessThanOrEqual</a></td><td>
Determines whether the first specified point comes before (has inferior sorting value than) the second point, or it is equal to it. 
Coordinates evaluation priority is first X, then Y, then Z.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Multiply_1">Multiply(Double, Point3d)</a></td><td>
Multiplies a <a href="T_Rhino_Geometry_Point3d">Point3d</a> by a number.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Multiply">Multiply(Point3d, Double)</a></td><td>
Multiplies a <a href="T_Rhino_Geometry_Point3d">Point3d</a> by a number.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Subtraction">Subtraction(Point3d, Point3d)</a></td><td>
Subtracts a point from another point.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Subtraction_1">Subtraction(Point3d, Vector3d)</a></td><td>
Subtracts a vector from a point.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_UnaryNegation">UnaryNegation</a></td><td>
Computes the additive inverse of all coordinates in the point, and returns the new point.</td></tr></table>&nbsp;
<a href="#point3d-operators-and-type-conversions">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Point3d">Point3d Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />