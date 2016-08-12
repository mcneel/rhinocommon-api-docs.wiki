# Vector3f Structure
 

Represents the three components of a vector in three-dimensional space, using <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>-precision floating point numbers.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct Vector3f : IEquatable<Vector3f>, 
	IComparable<Vector3f>, IComparable
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure Vector3f
	Implements IEquatable(Of Vector3f), IComparable(Of Vector3f), 
	IComparable
```

The Vector3f type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3f__ctor">Vector3f</a></td><td>
Constructs a new vector from 3 single precision numbers.</td></tr></table>&nbsp;
<a href="#vector3f-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Vector3f_IsUnitVector">IsUnitVector</a></td><td>
Gets a value indicating whether or not this is a unit vector. A unit vector has length 1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Vector3f_IsZero">IsZero</a></td><td>
Gets a value indicating whether the X, Y, and Z values are all equal to 0.0.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Vector3f_Length">Length</a></td><td>
Computes the length (or magnitude, or size) of this vector. This is an application of Pythagoras' theorem. If this vector is invalid, its length is considered 0.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Vector3f_Unset">Unset</a></td><td>
Gets the value of the vector with each component set to RhinoMath.UnsetValue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Vector3f_X">X</a></td><td>
Gets or sets the X (first) component of this vector.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Vector3f_XAxis">XAxis</a></td><td>
Gets the value of the vector with components 1,0,0.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Vector3f_Y">Y</a></td><td>
Gets or sets the Y (second) component of this vector.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Vector3f_YAxis">YAxis</a></td><td>
Gets the value of the vector with components 0,1,0.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Vector3f_Z">Z</a></td><td>
Gets or sets the Z (third) component of this vector.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Vector3f_ZAxis">ZAxis</a></td><td>
Gets the value of the vector with components 0,0,1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Vector3f_Zero">Zero</a></td><td>
Gets the value of the vector with components 0,0,0.</td></tr></table>&nbsp;
<a href="#vector3f-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_Add">Add(Point3f, Vector3f)</a></td><td>
Sums up a point and a vector, and returns a new point. 
(Provided for languages that do not support operator overloading. You can use the + operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_Add_1">Add(Vector3f, Vector3f)</a></td><td>
Sums up two vectors. 
(Provided for languages that do not support operator overloading. You can use the + operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3f_CompareTo">CompareTo</a></td><td>
Compares this Vector3f with another Vector3f. 
Component evaluation priority is first X, then Y, then Z.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_CrossProduct">CrossProduct</a></td><td>
Computes the cross product (or vector product, or exterior product) of two vectors. 
This operation is not commutative.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_Divide">Divide(Vector3f, Double)</a></td><td>
Divides a Vector3f by a number, having the effect of shrinking it, t times. 
(Provided for languages that do not support operator overloading. You can use the / operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_Divide_1">Divide(Vector3f, Single)</a></td><td>
Divides a Vector3f by a number, having the effect of shrinking it, t times. 
(Provided for languages that do not support operator overloading. You can use the / operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3f_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are withing epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3f_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified System.Object is a Vector3f and has the same values as the present vector.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3f_Equals">Equals(Vector3f)</a></td><td>
Determines whether the specified vector has the same values as the present vector.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3f_GetHashCode">GetHashCode</a></td><td>
Computes a hash number that represents the current vector.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_Multiply_2">Multiply(Single, Vector3f)</a></td><td>
Multiplies a vector by a number, having the effect of scaling it. 
(Provided for languages that do not support operator overloading. You can use the * operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_Multiply">Multiply(Vector3f, Vector3f)</a></td><td>
Multiplies two Vector3f together, returning the dot (internal) product of the two. This is not the cross product. 
(Provided for languages that do not support operator overloading. You can use the * operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_Multiply_1">Multiply(Vector3f, Single)</a></td><td>
Multiplies a vector by a number, having the effect of scaling it. 
(Provided for languages that do not support operator overloading. You can use the * operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_Negate">Negate</a></td><td>
Computes the reversed vector. 
(Provided for languages that do not support operator overloading. You can use the - unary operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3f_PerpendicularTo">PerpendicularTo</a></td><td>
Sets this vector to be perpendicular to another vector. Result is not unitized.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3f_Reverse">Reverse</a></td><td>
Reverses this vector in place (reverses the direction). 
If this vector contains RhinoMath.UnsetValue, the reverse will also be invalid and false will be returned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3f_Rotate">Rotate</a></td><td>
Rotates this vector around a given axis.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_Subtract">Subtract</a></td><td>
Subtracts the second vector from the first one. 
(Provided for languages that do not support operator overloading. You can use the - operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3f_ToString">ToString</a></td><td>
Constructs the string representation of the current vector.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3f_Transform">Transform</a></td><td>
Transforms the vector in place. 
The transformation matrix acts on the left of the vector; i.e.,

result = transformation*vector</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3f_Unitize">Unitize</a></td><td>
Unitizes the vector in place. A unit vector has length 1 unit. 
An invalid or zero length vector cannot be unitized.</td></tr></table>&nbsp;
<a href="#vector3f-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_op_Addition">Addition(Point3f, Vector3f)</a></td><td>
Sums up a point and a vector, and returns a new point.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_op_Addition_1">Addition(Vector3f, Vector3f)</a></td><td>
Sums up two vectors.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_op_Division">Division(Vector3f, Double)</a></td><td>
Divides a Vector3f by a number, having the effect of shrinking it, t times.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_op_Division_1">Division(Vector3f, Single)</a></td><td>
Divides a Vector3f by a number, having the effect of shrinking it, t times.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_op_Equality">Equality</a></td><td>
Determines whether two vectors have equal values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_op_Explicit">Explicit(Vector3d to Vector3f)</a></td><td>
Converts a double-precision vector in a single-precision vector. Needs explicit casting to help retain precision.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_op_GreaterThan">GreaterThan</a></td><td>
Determines whether the first specified vector comes after (has superior sorting value than) the second vector. 
Components evaluation priority is first X, then Y, then Z.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_op_GreaterThanOrEqual">GreaterThanOrEqual</a></td><td>
Determines whether the first specified vector comes after (has superior sorting value than) the second vector, or it is equal to it. 
Components evaluation priority is first X, then Y, then Z.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_op_Inequality">Inequality</a></td><td>
Determines whether two vectors have different values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_op_LessThan">LessThan</a></td><td>
Determines whether the first specified vector comes before (has inferior sorting value than) the second vector. 
Components evaluation priority is first X, then Y, then Z.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_op_LessThanOrEqual">LessThanOrEqual</a></td><td>
Determines whether the first specified vector comes before (has inferior sorting value than) the second vector, or it is equal to it. 
Components evaluation priority is first X, then Y, then Z.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_op_Multiply_2">Multiply(Single, Vector3f)</a></td><td>
Multiplies a vector by a number, having the effect of scaling it.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_op_Multiply">Multiply(Vector3f, Vector3f)</a></td><td>
Multiplies two Vector3f together, returning the dot (internal) product of the two. This is not the cross product.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_op_Multiply_1">Multiply(Vector3f, Single)</a></td><td>
Multiplies a vector by a number, having the effect of scaling it.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_op_Subtraction">Subtraction</a></td><td>
Subtracts the second vector from the first one.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_op_UnaryNegation">UnaryNegation</a></td><td>
Computes the opposite vector.</td></tr></table>&nbsp;
<a href="#vector3f-structure">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />