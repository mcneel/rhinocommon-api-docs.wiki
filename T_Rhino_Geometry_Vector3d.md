# Vector3d Structure
 

Represents the three components of a vector in three-dimensional space, using <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>-precision floating point numbers.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct Vector3d : ISerializable, IEquatable<Vector3d>, 
	IComparable<Vector3d>, IComparable
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure Vector3d
	Implements ISerializable, IEquatable(Of Vector3d), 
	IComparable(Of Vector3d), IComparable
```

The Vector3d type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3d__ctor">Vector3d(Point3d)</a></td><td>
Initializes a new instance of a vector, copying the three components from the three coordinates of a point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3d__ctor_1">Vector3d(Vector3d)</a></td><td>
Initializes a new instance of a vector, copying the three components from a vector.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3d__ctor_2">Vector3d(Vector3f)</a></td><td>
Initializes a new instance of a vector, copying the three components from a single-precision vector.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3d__ctor_3">Vector3d(Double, Double, Double)</a></td><td>
Initializes a new instance of a vector, using its three components.</td></tr></table>&nbsp;
<a href="#vector3d-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Vector3d_IsUnitVector">IsUnitVector</a></td><td>
Gets a value indicating whether or not this is a unit vector. A unit vector has length 1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Vector3d_IsValid">IsValid</a></td><td>
Gets a value indicating whether this vector is valid. A valid vector must be formed of valid component values for x, y and z.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Vector3d_IsZero">IsZero</a></td><td>
Gets a value indicating whether the X, Y, and Z values are all equal to 0.0.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Vector3d_Item">Item</a></td><td>
Gets or sets a vector component at the given index.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Vector3d_Length">Length</a></td><td>
Computes the length (or magnitude, or size) of this vector. This is an application of Pythagoras' theorem. If this vector is invalid, its length is considered 0.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Vector3d_MaximumCoordinate">MaximumCoordinate</a></td><td>
Gets the largest (both positive and negative) component value in this vector.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Vector3d_MinimumCoordinate">MinimumCoordinate</a></td><td>
Gets the smallest (both positive and negative) component value in this vector.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Vector3d_SquareLength">SquareLength</a></td><td>
Computes the squared length (or magnitude, or size) of this vector. This is an application of Pythagoras' theorem. While the Length property checks for input validity, this property does not. You should check validity in advance, if this vector can be invalid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Vector3d_Unset">Unset</a></td><td>
Gets the value of the vector with each component set to RhinoMath.UnsetValue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Vector3d_X">X</a></td><td>
Gets or sets the X (first) component of the vector.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Vector3d_XAxis">XAxis</a></td><td>
Gets the value of the vector with components 1,0,0.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Vector3d_Y">Y</a></td><td>
Gets or sets the Y (second) component of the vector.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Vector3d_YAxis">YAxis</a></td><td>
Gets the value of the vector with components 0,1,0.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Vector3d_Z">Z</a></td><td>
Gets or sets the Z (third) component of the vector.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Vector3d_ZAxis">ZAxis</a></td><td>
Gets the value of the vector with components 0,0,1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Vector3d_Zero">Zero</a></td><td>
Gets the value of the vector with components 0,0,0.</td></tr></table>&nbsp;
<a href="#vector3d-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_Add">Add</a></td><td>
Sums up two vectors. 
(Provided for languages that do not support operator overloading. You can use the + operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3d_CompareTo">CompareTo</a></td><td>
Compares this Vector3d with another Vector3d. 
Component evaluation priority is first X, then Y, then Z.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_CrossProduct">CrossProduct</a></td><td>
Computes the cross product (or vector product, or exterior product) of two vectors. 
This operation is not commutative.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_Divide">Divide</a></td><td>
Divides a Vector3d by a number, having the effect of shrinking it. 
(Provided for languages that do not support operator overloading. You can use the / operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3d_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3d_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified System.Object is a Vector3d and has the same values as the present vector.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3d_Equals">Equals(Vector3d)</a></td><td>
Determines whether the specified vector has the same value as the present vector.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3d_GetHashCode">GetHashCode</a></td><td>
Computes the hash code for the current vector.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Vector3d_IsParallelTo">IsParallelTo(Vector3d)</a></td><td>
Determines whether this vector is parallel to another vector, within one degree (within Pi / 180).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3d_IsParallelTo_1">IsParallelTo(Vector3d, Double)</a></td><td>
Determines whether this vector is parallel to another vector, within a provided tolerance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3d_IsPerpendicularTo">IsPerpendicularTo(Vector3d)</a></td><td>
Test to see whether this vector is perpendicular to within one degree of another one.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3d_IsPerpendicularTo_1">IsPerpendicularTo(Vector3d, Double)</a></td><td>
Determines whether this vector is perpendicular to another vector, within a provided angle tolerance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3d_IsTiny">IsTiny()</a></td><td>
Uses RhinoMath.ZeroTolerance for IsTiny calculation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Vector3d_IsTiny_1">IsTiny(Double)</a></td><td>
Determines whether a vector is very short.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_Multiply_2">Multiply(Double, Vector3d)</a></td><td>
Multiplies a vector by a number, having the effect of scaling it. 
(Provided for languages that do not support operator overloading. You can use the * operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_Multiply">Multiply(Vector3d, Vector3d)</a></td><td>
Multiplies two vectors together, returning the dot product (or inner product). This differs from the cross product. 
(Provided for languages that do not support operator overloading. You can use the * operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_Multiply_1">Multiply(Vector3d, Double)</a></td><td>
Multiplies a vector by a number, having the effect of scaling it. 
(Provided for languages that do not support operator overloading. You can use the * operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_Negate">Negate</a></td><td>
Computes the reversed vector. 
(Provided for languages that do not support operator overloading. You can use the - unary operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3d_PerpendicularTo">PerpendicularTo</a></td><td>
Sets this vector to be perpendicular to another vector. Result is not unitized.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3d_Reverse">Reverse</a></td><td>
Reverses this vector in place (reverses the direction). 
If this vector is Invalid, no changes will occur and false will be returned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3d_Rotate">Rotate</a></td><td>
Rotates this vector around a given axis.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_Subtract">Subtract</a></td><td>
Subtracts the second vector from the first one. 
(Provided for languages that do not support operator overloading. You can use the - operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3d_ToString">ToString</a></td><td>
Returns the string representation of the current vector, in the form X,Y,Z.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3d_Transform">Transform</a></td><td>
Transforms the vector in place. 
The transformation matrix acts on the left of the vector; i.e.,

result = transformation*vector</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3d_Unitize">Unitize</a></td><td>
Unitizes the vector in place. A unit vector has length 1 unit. 
An invalid or zero length vector cannot be unitized.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_VectorAngle">VectorAngle(Vector3d, Vector3d)</a></td><td>
Compute the angle between two vectors. 
This operation is commutative.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_VectorAngle_1">VectorAngle(Vector3d, Vector3d, Plane)</a></td><td>
Computes the angle on a plane between two vectors.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_VectorAngle_2">VectorAngle(Vector3d, Vector3d, Vector3d)</a></td><td>
Computes the angle of v1, v2 with a normal vector.</td></tr></table>&nbsp;
<a href="#vector3d-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_op_Addition">Addition</a></td><td>
Sums up two vectors.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_op_Division">Division</a></td><td>
Divides a Vector3d by a number, having the effect of shrinking it.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_op_Equality">Equality</a></td><td>
Determines whether two vectors have the same value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_op_GreaterThan">GreaterThan</a></td><td>
Determines whether the first specified vector comes after (has superior sorting value than) the second vector. 
Components evaluation priority is first X, then Y, then Z.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_op_GreaterThanOrEqual">GreaterThanOrEqual</a></td><td>
Determines whether the first specified vector comes after (has superior sorting value than) the second vector, or it is equal to it. 
Components evaluation priority is first X, then Y, then Z.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_op_Implicit">Implicit(Vector3f to Vector3d)</a></td><td>
Converts a single-precision (float) vector in a double-precision vector, without needing casting.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_op_Inequality">Inequality</a></td><td>
Determines whether two vectors have different values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_op_LessThan">LessThan</a></td><td>
Determines whether the first specified vector comes before (has inferior sorting value than) the second vector. 
Components evaluation priority is first X, then Y, then Z.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_op_LessThanOrEqual">LessThanOrEqual</a></td><td>
Determines whether the first specified vector comes before (has inferior sorting value than) the second vector, or it is equal to it. 
Components evaluation priority is first X, then Y, then Z.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_op_Multiply_2">Multiply(Double, Vector3d)</a></td><td>
Multiplies a vector by a number, having the effect of scaling it.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_op_Multiply">Multiply(Vector3d, Vector3d)</a></td><td>
Multiplies two vectors together, returning the dot product (or inner product). This differs from the cross product.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_op_Multiply_1">Multiply(Vector3d, Double)</a></td><td>
Multiplies a vector by a number, having the effect of scaling it.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_op_Subtraction">Subtraction</a></td><td>
Subtracts the second vector from the first one.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_op_UnaryNegation">UnaryNegation</a></td><td>
Computes the opposite vector.</td></tr></table>&nbsp;
<a href="#vector3d-structure">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />