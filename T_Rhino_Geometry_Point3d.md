# Point3d Structure
 

Represents the three coordinates of a point in three-dimensional space, using <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>-precision floating point values.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct Point3d : ISerializable, IEquatable<Point3d>, 
	IComparable<Point3d>, IComparable
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure Point3d
	Implements ISerializable, IEquatable(Of Point3d), 
	IComparable(Of Point3d), IComparable
```

The Point3d type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3d__ctor">Point3d(Point3d)</a></td><td>
Initializes a new point by copying coordinates from another point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3d__ctor_1">Point3d(Point3f)</a></td><td>
Initializes a new point by copying coordinates from a single-precision point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3d__ctor_2">Point3d(Point4d)</a></td><td>
Initializes a new point by copying coordinates from a four-dimensional point. The first three coordinates are divided by the last one. If the W (fourth) dimension of the input point is zero, then it will be just discarded.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3d__ctor_3">Point3d(Vector3d)</a></td><td>
Initializes a new point by copying coordinates from the components of a vector.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Point3d__ctor_4">Point3d(Double, Double, Double)</a></td><td>
Initializes a new point by defining the X, Y and Z coordinates.</td></tr></table>&nbsp;
<a href="#point3d-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point3d_IsValid">IsValid</a></td><td>
Each coordinate of the point must pass the <a href="M_Rhino_RhinoMath_IsValidDouble">IsValidDouble(Double)</a> test.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point3d_Item">Item</a></td><td>
Gets or sets an indexed coordinate of this point.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point3d_MaximumCoordinate">MaximumCoordinate</a></td><td>
Gets the largest (both positive and negative) valid coordinate in this point, or RhinoMath.UnsetValue if no coordinate is valid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point3d_MinimumCoordinate">MinimumCoordinate</a></td><td>
Gets the smallest (both positive and negative) coordinate value in this point.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Point3d_Origin">Origin</a></td><td>
Gets the value of a point at location 0,0,0.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Point3d_Unset">Unset</a></td><td>
Gets the value of a point at location RhinoMath.UnsetValue,RhinoMath.UnsetValue,RhinoMath.UnsetValue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point3d_X">X</a></td><td>
Gets or sets the X (first) coordinate of this point.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point3d_Y">Y</a></td><td>
Gets or sets the Y (second) coordinate of this point.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point3d_Z">Z</a></td><td>
Gets or sets the Z (third) coordinate of this point.</td></tr></table>&nbsp;
<a href="#point3d-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_Add">Add(Point3d, Point3d)</a></td><td>
Sums two Point3d instances. 
(Provided for languages that do not support operator overloading. You can use the + operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_Add_1">Add(Point3d, Vector3d)</a></td><td>
Sums up a point and a vector, and returns a new point. 
(Provided for languages that do not support operator overloading. You can use the + operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_Add_2">Add(Point3d, Vector3f)</a></td><td>
Sums up a point and a vector, and returns a new point. 
(Provided for languages that do not support operator overloading. You can use the + operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_Add_3">Add(Vector3d, Point3d)</a></td><td>
Sums up a point and a vector, and returns a new point. 
(Provided for languages that do not support operator overloading. You can use the + operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_ArePointsCoplanar">ArePointsCoplanar</a></td><td>
Determines whether a set of points is coplanar within a given tolerance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3d_CompareTo">CompareTo</a></td><td>
Compares this Point3d with another Point3d. 
Component evaluation priority is first X, then Y, then Z.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_CullDuplicates">CullDuplicates</a></td><td>
Removes duplicates in the supplied set of points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Point3d_DistanceTo">DistanceTo</a></td><td>
Computes the distance between two points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3d_DistanceToSquared">DistanceToSquared</a></td><td>
Computes the square of the distance between two points. 
This method is usually largely faster than DistanceTo().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_Divide">Divide</a></td><td>
Divides a Point3d by a number. 
(Provided for languages that do not support operator overloading. You can use the / operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3d_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3d_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is a Point3d and has the same values as the present point.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3d_Equals">Equals(Point3d)</a></td><td>
Determines whether the specified Point3d has the same values as the present point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_FromPoint3f">FromPoint3f</a></td><td>
Converts a single-precision point in a double-precision point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3d_GetHashCode">GetHashCode</a></td><td>
Computes a hash code for the present point.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3d_Interpolate">Interpolate</a></td><td>
Interpolate between two points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_Multiply_1">Multiply(Double, Point3d)</a></td><td>
Multiplies a Point3d by a number. 
(Provided for languages that do not support operator overloading. You can use the * operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_Multiply">Multiply(Point3d, Double)</a></td><td>
Multiplies a Point3d by a number. 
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
<a href="#point3d-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Addition">Addition(Point3d, Point3d)</a></td><td>
Sums two Point3d instances.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Addition_1">Addition(Point3d, Vector3d)</a></td><td>
Sums up a point and a vector, and returns a new point.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Addition_2">Addition(Point3d, Vector3f)</a></td><td>
Sums up a point and a vector, and returns a new point.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Addition_3">Addition(Vector3d, Point3d)</a></td><td>
Sums up a point and a vector, and returns a new point.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Division">Division</a></td><td>
Divides a Point3d by a number.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Equality">Equality</a></td><td>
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
Multiplies a Point3d by a number.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Multiply">Multiply(Point3d, Double)</a></td><td>
Multiplies a Point3d by a number.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Subtraction">Subtraction(Point3d, Point3d)</a></td><td>
Subtracts a point from another point.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_Subtraction_1">Subtraction(Point3d, Vector3d)</a></td><td>
Subtracts a vector from a point.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3d_op_UnaryNegation">UnaryNegation</a></td><td>
Computes the additive inverse of all coordinates in the point, and returns the new point.</td></tr></table>&nbsp;
<a href="#point3d-structure">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />