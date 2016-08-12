# Vector2d Structure
 

Represents the two components of a vector in two-dimensional space, using <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>-precision floating point numbers.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct Vector2d : ISerializable, IEquatable<Vector2d>, 
	IComparable<Vector2d>, IComparable
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure Vector2d
	Implements ISerializable, IEquatable(Of Vector2d), 
	IComparable(Of Vector2d), IComparable
```

The Vector2d type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector2d__ctor">Vector2d</a></td><td>
Initializes a new instance of the vector based on two, X and Y, components.</td></tr></table>&nbsp;
<a href="#vector2d-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Vector2d_IsValid">IsValid</a></td><td>
Gets a value indicating whether this vector is valid. A valid vector must be formed of valid component values for x, y and z.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Vector2d_Length">Length</a></td><td>
Computes the length (or magnitude, or size) of this vector. This is an application of Pythagoras' theorem.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Vector2d_Unset">Unset</a></td><td>
Gets the value of the vector with components set as RhinoMath.UnsetValue,RhinoMath.UnsetValue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Vector2d_X">X</a></td><td>
Gets or sets the X (first) component of this vector.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Vector2d_Y">Y</a></td><td>
Gets or sets the Y (second) component of this vector.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Vector2d_Zero">Zero</a></td><td>
Gets the value of the vector with components 0,0.</td></tr></table>&nbsp;
<a href="#vector2d-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2d_Add">Add</a></td><td>
Sums up two vectors. 
(Provided for languages that do not support operator overloading. You can use the + operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector2d_CompareTo">CompareTo</a></td><td>
Compares this Vector2d with another Vector2d. 
Components evaluation priority is first X, then Y.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2d_Divide">Divide</a></td><td>
Divides a Vector2d by a number, having the effect of shrinking it. 
(Provided for languages that do not support operator overloading. You can use the / operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector2d_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector2d_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified System.Object is a Vector2d and has the same value as the present vector.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector2d_Equals">Equals(Vector2d)</a></td><td>
Determines whether the specified vector has the same value as the present vector.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector2d_GetHashCode">GetHashCode</a></td><td>
Provides a hashing value for the present vector.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector2d_IsTiny">IsTiny()</a></td><td>
Uses RhinoMath.ZeroTolerance for IsTiny calculation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Vector2d_IsTiny_1">IsTiny(Double)</a></td><td>
Determines whether a vector is very short.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2d_Multiply_2">Multiply(Double, Vector2d)</a></td><td>
Multiplies a vector by a number, having the effect of scaling it. 
(Provided for languages that do not support operator overloading. You can use the * operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2d_Multiply">Multiply(Vector2d, Vector2d)</a></td><td>
Multiplies two vectors together, returning the dot product (or inner product). 
(Provided for languages that do not support operator overloading. You can use the * operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2d_Multiply_1">Multiply(Vector2d, Double)</a></td><td>
Multiplies a vector by a number, having the effect of scaling it. 
(Provided for languages that do not support operator overloading. You can use the * operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2d_Negate">Negate</a></td><td>
Computes the reversed vector. 
(Provided for languages that do not support operator overloading. You can use the - unary operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2d_Subtract">Subtract</a></td><td>
Subtracts the second vector from the first one. 
(Provided for languages that do not support operator overloading. You can use the - operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector2d_ToString">ToString</a></td><td>
Constructs a string representation of the current vector.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector2d_Unitize">Unitize</a></td><td>
Unitizes the vector in place. A unit vector has length 1 unit. 
An invalid or zero length vector cannot be unitized.</td></tr></table>&nbsp;
<a href="#vector2d-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2d_op_Addition">Addition</a></td><td>
Sums up two vectors.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2d_op_Division">Division</a></td><td>
Divides a Vector2d by a number, having the effect of shrinking it.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2d_op_Equality">Equality</a></td><td>
Determines whether two vectors have equal values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2d_op_GreaterThan">GreaterThan</a></td><td>
Determines whether the first specified vector comes after (has superior sorting value than) the second vector. 
Components have decreasing evaluation priority: first X, then Y.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2d_op_GreaterThanOrEqual">GreaterThanOrEqual</a></td><td>
Determines whether the first specified vector comes after (has superior sorting value than) the second vector, or it is equal to it. 
Components have decreasing evaluation priority: first X, then Y.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2d_op_Inequality">Inequality</a></td><td>
Determines whether two vectors have different values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2d_op_LessThan">LessThan</a></td><td>
Determines whether the first specified vector comes before (has inferior sorting value than) the second vector. 
Components have decreasing evaluation priority: first X, then Y.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2d_op_LessThanOrEqual">LessThanOrEqual</a></td><td>
Determines whether the first specified vector comes before (has inferior sorting value than) the second vector, or it is equal to it. 
Components have decreasing evaluation priority: first X, then Y.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2d_op_Multiply_2">Multiply(Double, Vector2d)</a></td><td>
Multiplies a vector by a number, having the effect of scaling it.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2d_op_Multiply">Multiply(Vector2d, Vector2d)</a></td><td>
Multiplies two vectors together, returning the dot product (or inner product).</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2d_op_Multiply_1">Multiply(Vector2d, Double)</a></td><td>
Multiplies a vector by a number, having the effect of scaling it.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2d_op_Subtraction">Subtraction</a></td><td>
Subtracts the second vector from the first one.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2d_op_UnaryNegation">UnaryNegation</a></td><td>
Computes the opposite vector.</td></tr></table>&nbsp;
<a href="#vector2d-structure">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />