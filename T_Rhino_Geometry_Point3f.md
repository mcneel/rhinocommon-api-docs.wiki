# Point3f Structure
 

Represents the three coordinates of a point in three-dimensional space, using <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>-precision floating point numbers.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct Point3f : IEquatable<Point3f>, 
	IComparable<Point3f>, IComparable
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure Point3f
	Implements IEquatable(Of Point3f), IComparable(Of Point3f), 
	IComparable
```

The Point3f type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3f__ctor">Point3f</a></td><td>
Initializes a new two-dimensional vector from two components.</td></tr></table>&nbsp;
<a href="#point3f-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point3f_IsValid">IsValid</a></td><td>
Each coordinate of the point must pass the <a href="M_Rhino_RhinoMath_IsValidSingle">IsValidSingle(Single)</a> test.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Point3f_Origin">Origin</a></td><td>
Gets the value of a point at location 0,0,0.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Point3f_Unset">Unset</a></td><td>
Gets the value of a point at location RhinoMath.UnsetValue,RhinoMath.UnsetValue,RhinoMath.UnsetValue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point3f_X">X</a></td><td>
Gets or sets the X (first) component of the vector.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point3f_Y">Y</a></td><td>
Gets or sets the Y (second) component of the vector.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point3f_Z">Z</a></td><td>
Gets or sets the Z (third) component of the vector.</td></tr></table>&nbsp;
<a href="#point3f-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3f_CompareTo">CompareTo</a></td><td>
Compares this Point3f with another Point3f. 
Component evaluation priority is first X, then Y, then Z.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Point3f_DistanceTo">DistanceTo</a></td><td>
Computes the distance between two points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3f_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are withing epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3f_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified System.Object is a Point3f and has the same values as the present point.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3f_Equals">Equals(Point3f)</a></td><td>
Determines whether the specified Point3f has the same values as the present point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3f_GetHashCode">GetHashCode</a></td><td>
Computes a hash code for the present point.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3f_Subtract">Subtract</a></td><td>
Subtracts a point from another point. 
(Provided for languages that do not support operator overloading. You can use the - operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3f_ToString">ToString</a></td><td>
Constructs the string representation for the current point.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point3f_Transform">Transform</a></td><td>
Transforms the present point in place. The transformation matrix acts on the left of the point. i.e., 
result = transformation*point</td></tr></table>&nbsp;
<a href="#point3f-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3f_op_Addition">Addition</a></td><td>
Adds a point to another point.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3f_op_Equality">Equality</a></td><td>
Determines whether two points have equal values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3f_op_Explicit">Explicit(Point3d to Point3f)</a></td><td>
Converts a double-precision point in a single-precision point. Needs explicit casting to help retain precision.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3f_op_GreaterThan">GreaterThan</a></td><td>
Determines whether the first specified point comes after (has superior sorting value than) the second point. 
Coordinates evaluation priority is first X, then Y, then Z.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3f_op_GreaterThanOrEqual">GreaterThanOrEqual</a></td><td>
Determines whether the first specified point comes after (has superior sorting value than) the second point, or it is equal to it. 
Coordinates evaluation priority is first X, then Y, then Z.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3f_op_Inequality">Inequality</a></td><td>
Determines whether two points have different values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3f_op_LessThan">LessThan</a></td><td>
Determines whether the first specified point comes before (has inferior sorting value than) the second point. 
Coordinates evaluation priority is first X, then Y, then Z.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3f_op_LessThanOrEqual">LessThanOrEqual</a></td><td>
Determines whether the first specified point comes before (has inferior sorting value than) the second point, or it is equal to it. 
Coordinates evaluation priority is first X, then Y, then Z.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3f_op_Multiply_1">Multiply(Single, Point3f)</a></td><td>
Multiplies a point by a factor.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3f_op_Multiply">Multiply(Point3f, Single)</a></td><td>
Multiplies a point by a factor.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point3f_op_Subtraction">Subtraction</a></td><td>
Subtracts a point from another point.</td></tr></table>&nbsp;
<a href="#point3f-structure">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />