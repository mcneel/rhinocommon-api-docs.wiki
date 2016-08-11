# Point2d Structure
 

Represents the two coordinates of a point in two-dimensional space, using <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>-precision floating point numbers.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct Point2d : ISerializable, IEquatable<Point2d>, 
	IComparable<Point2d>, IComparable, IEpsilonComparable<Point2d>
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure Point2d
	Implements ISerializable, IEquatable(Of Point2d), 
	IComparable(Of Point2d), IComparable, IEpsilonComparable(Of Point2d)
```

The Point2d type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point2d__ctor">Point2d(Point2d)</a></td><td>
Initializes a new instance of Point2d by copying another Point2d.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point2d__ctor_1">Point2d(Point3d)</a></td><td>
Initializes a new instance of <a href="T_Rhino_Geometry_Point3d">Point3d</a> by copying the first two coordiantes of a <a href="T_Rhino_Geometry_Point3d">Point3d</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point2d__ctor_2">Point2d(Vector2d)</a></td><td>
Initializes a new instance of Point2d by converting a vector.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point2d__ctor_3">Point2d(Double, Double)</a></td><td>
Initializes a new instance of Point2d from coordinates.</td></tr></table>&nbsp;
<a href="#point2d-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point2d_IsValid">IsValid</a></td><td>
If any coordinate of a point is UnsetValue, then the point is not valid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point2d_Item">Item</a></td><td>
Accesses the coordinates of this point.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point2d_MaximumCoordinate">MaximumCoordinate</a></td><td>
Gets the largest valid coordinate, or RhinoMath.UnsetValue if no coordinate is valid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point2d_MinimumCoordinate">MinimumCoordinate</a></td><td>
Gets the smallest (both positive and negative) valid coordinate, or RhinoMath.UnsetValue if no coordinate is valid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Point2d_Origin">Origin</a></td><td>
Gets a point at 0,0.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Point2d_Unset">Unset</a></td><td>
Gets a point at RhinoMath.UnsetValue,RhinoMath.UnsetValue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point2d_X">X</a></td><td>
Gets or sets the X (first) coordinate of the point.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point2d_Y">Y</a></td><td>
Gets or sets the Y (second) coordinate of the point.</td></tr></table>&nbsp;
<a href="#point2d-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2d_Add">Add(Point2d, Point2d)</a></td><td>
Adds a point with a point. 
(Provided for languages that do not support operator overloading. You can use the + operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2d_Add_1">Add(Point2d, Vector2d)</a></td><td>
Adds a point with a vector. 
(Provided for languages that do not support operator overloading. You can use the + operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2d_Add_2">Add(Vector2d, Point2d)</a></td><td>
Adds a vector with a point. 
(Provided for languages that do not support operator overloading. You can use the + operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point2d_CompareTo">CompareTo</a></td><td>
Compares this Point2d with another Point2d. 
Coordinates evaluation priority is first X, then Y.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Point2d_DistanceTo">DistanceTo</a></td><td>
Computes the distance between two points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2d_Divide">Divide</a></td><td>
Divides a Point2d by a number. 
(Provided for languages that do not support operator overloading. You can use the / operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point2d_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point2d_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified System.Object is a Point2d and has the same values as the present point.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point2d_Equals">Equals(Point2d)</a></td><td>
Determines whether the specified Point2d has the same values as the present point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point2d_GetHashCode">GetHashCode</a></td><td>
Computes a hash number that represents the current point.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2d_Multiply_1">Multiply(Double, Point2d)</a></td><td>
Multiplies a Point2d by a number. 
(Provided for languages that do not support operator overloading. You can use the * operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2d_Multiply">Multiply(Point2d, Double)</a></td><td>
Multiplies a Point2d by a number. 
(Provided for languages that do not support operator overloading. You can use the * operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2d_Subtract">Subtract(Point2d, Point2d)</a></td><td>
Subtracts the second point from the first point. 
(Provided for languages that do not support operator overloading. You can use the - operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2d_Subtract_1">Subtract(Point2d, Vector2d)</a></td><td>
Subtracts a vector from a point. 
(Provided for languages that do not support operator overloading. You can use the - operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point2d_ToString">ToString</a></td><td>
Constructs the string representation for the current point.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point2d_Transform">Transform</a></td><td>
Transforms the present point in place. The transformation matrix acts on the left of the point. i.e., 
result = transformation*point</td></tr></table>&nbsp;
<a href="#point2d-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2d_op_Addition">Addition(Point2d, Point2d)</a></td><td>
Adds a point with a point.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2d_op_Addition_1">Addition(Point2d, Vector2d)</a></td><td>
Adds a point with a vector.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2d_op_Addition_2">Addition(Vector2d, Point2d)</a></td><td>
Adds a vector with a point.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2d_op_Division">Division</a></td><td>
Divides a Point2d by a number.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2d_op_Equality">Equality</a></td><td>
Determines whether two Point2d have equal values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2d_op_GreaterThan">GreaterThan</a></td><td>
Determines whether the first specified Point2d comes after (has superior sorting value than) the second point. 
Coordinates evaluation priority is first X, then Y.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2d_op_GreaterThanOrEqual">GreaterThanOrEqual</a></td><td>
Determines whether the first specified Point2d comes after (has superior sorting value than) the second point, or it is equal to it. 
Coordinates evaluation priority is first X, then Y.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2d_op_Inequality">Inequality</a></td><td>
Determines whether two Point2d have different values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2d_op_LessThan">LessThan</a></td><td>
Determines whether the first specified point comes before (has inferior sorting value than) the second point. 
Coordinates evaluation priority is first X, then Y.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2d_op_LessThanOrEqual">LessThanOrEqual</a></td><td>
Determines whether the first specified point comes before (has inferior sorting value than) the second point, or it is equal to it. 
Coordinates evaluation priority is first X, then Y.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2d_op_Multiply_1">Multiply(Double, Point2d)</a></td><td>
Multiplies a Point2d by a number.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2d_op_Multiply">Multiply(Point2d, Double)</a></td><td>
Multiplies a Point2d by a number.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2d_op_Subtraction">Subtraction(Point2d, Point2d)</a></td><td>
Subtracts point2 from point1.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2d_op_Subtraction_1">Subtraction(Point2d, Vector2d)</a></td><td>
Subtracts a vector from a point.</td></tr></table>&nbsp;
<a href="#point2d-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />