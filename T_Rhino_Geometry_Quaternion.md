# Quaternion Structure
 

Represents the four coefficient values in a quaternion. 
The first value <i>a</i> is the real part, while the rest multipies <i>i</i>, <i>j</i> and <i>k</i>, that are imaginary.

quaternion = a + bi + cj + dk


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct Quaternion : IEquatable<Quaternion>, 
	IEpsilonComparable<Quaternion>
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure Quaternion
	Implements IEquatable(Of Quaternion), IEpsilonComparable(Of Quaternion)
```

The Quaternion type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Quaternion__ctor">Quaternion</a></td><td>
Initializes a new quaternion with the provided coefficients.</td></tr></table>&nbsp;
<a href="#quaternion-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Quaternion_A">A</a></td><td>
Gets or sets the real part of the quaternion.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Quaternion_B">B</a></td><td>
Gets or sets the first imaginary coefficient of the quaternion.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Quaternion_C">C</a></td><td>
Gets or sets the second imaginary coefficient of the quaternion.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Quaternion_Conjugate">Conjugate</a></td><td>
Gets a new quaternion that is the conjugate of this quaternion. 
This is (a,-b,-c,-d)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Quaternion_D">D</a></td><td>
Gets or sets the third imaginary coefficient of the quaternion.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Quaternion_I">I</a></td><td>
Returns the (0,1,0,0) quaternion.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Quaternion_Identity">Identity</a></td><td>
Returns the (1,0,0,0) quaternion.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Quaternion_Inverse">Inverse</a></td><td>
Computes a new inverted quaternion, 
(a/L2, -b/L2, -c/L2, -d/L2),

where L2 = length squared = (a*a + b*b + c*c + d*d).
 This is the multiplicative inverse, i.e., (a,b,c,d)*(a/L2, -b/L2, -c/L2, -d/L2) = (1,0,0,0). If this is the zero quaternion, then the zero quaternion is returned.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Quaternion_IsScalar">IsScalar</a></td><td>
true if b, c, and d are all zero.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Quaternion_IsValid">IsValid</a></td><td>
Determines if the four coefficients are valid numbers within RhinoCommon. 
See <a href="M_Rhino_RhinoMath_IsValidDouble">IsValidDouble(Double)</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Quaternion_IsVector">IsVector</a></td><td>
true if a = 0 and at least one of b, c, or d is not zero.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Quaternion_IsZero">IsZero</a></td><td>
true if a, b, c, and d are all zero.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Quaternion_J">J</a></td><td>
Returns the (0,0,1,0) quaternion.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Quaternion_K">K</a></td><td>
Returns the (0,0,0,1) quaternion.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Quaternion_Length">Length</a></td><td>
Returns the length or norm of the quaternion.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Quaternion_LengthSquared">LengthSquared</a></td><td>
Gets the result of (a^2 + b^2 + c^2 + d^2).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Quaternion_Scalar">Scalar</a></td><td>
The real (scalar) part of the quaternion 
This is <a href="P_Rhino_Geometry_Quaternion_A">A</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Quaternion_Vector">Vector</a></td><td>
The imaginary part of the quaternion 
(B,C,D)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Quaternion_Zero">Zero</a></td><td>
Returns the dafault quaternion, where all coefficients are 0.</td></tr></table>&nbsp;
<a href="#quaternion-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Quaternion_CrossProduct">CrossProduct</a></td><td>
Computes the vector cross product of p and q = (0,x,y,z), 
where (x,y,z) = <a href="M_Rhino_Geometry_Vector3d_CrossProduct">CrossProduct</a>(p.<a href="P_Rhino_Geometry_Quaternion_Vector">Vector</a>,q.<a href="P_Rhino_Geometry_Quaternion_Vector">Vector</a>).

This <b>is not the same</b> as the quaternion product p*q.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Quaternion_Distance">Distance</a></td><td>
Returns the distance or norm of the difference between two quaternions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Quaternion_DistanceTo">DistanceTo</a></td><td>
Computes the distance or norm of the difference between this and another quaternion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Quaternion_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Quaternion_Equals_1">Equals(Object)</a></td><td>
Determines whether an object is a quaternion and has the same value of this quaternion.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Quaternion_Equals">Equals(Quaternion)</a></td><td>
Determines whether this quaternion has the same value of another quaternion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Quaternion_GetHashCode">GetHashCode</a></td><td>
Gets a non-unique but repeatable hashing code for this quaternion.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Quaternion_GetRotation">GetRotation(Plane)</a></td><td>
Returns the frame created by applying the quaternion's rotation to the canonical world frame (1,0,0),(0,1,0),(0,0,1).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Quaternion_GetRotation_1">GetRotation(Double, Vector3d)</a></td><td>
Returns the rotation defined by the quaternion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Quaternion_Invert">Invert</a></td><td>
Modifies this quaternion to become 
(a/L2, -b/L2, -c/L2, -d/L2),

where L2 = length squared = (a*a + b*b + c*c + d*d).

This is the multiplicative inverse, i.e., (a,b,c,d)*(a/L2, -b/L2, -c/L2, -d/L2) = (1,0,0,0).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Quaternion_MatrixForm">MatrixForm</a></td><td>
Returns 4x4 real valued matrix form of the quaternion a b c d -b a -d c -c d a -b -d -c b a which has the same arithmetic properties as the quaternion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Quaternion_Product">Product</a></td><td>
The quaternion product of p and q. This is the same value as p*q.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Quaternion_Rotate">Rotate</a></td><td>
Rotates a 3d vector. This operation is also called conjugation, because the result is the same as (q.Conjugate()*(0,x,y,x)*q/q.LengthSquared).Vector.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Quaternion_Rotation_1">Rotation(Double, Vector3d)</a></td><td>
Returns the unit quaternion cos(angle/2), sin(angle/2)*x, sin(angle/2)*y, sin(angle/2)*z where (x,y,z) is the unit vector parallel to axis. This is the unit quaternion that represents the rotation of angle about axis.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Quaternion_Rotation">Rotation(Plane, Plane)</a></td><td>
Returns the unit quaternion that represents the the rotation that maps plane0.xaxis to plane1.xaxis, plane0.yaxis to plane1.yaxis, and plane0.zaxis to plane1.zaxis.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Quaternion_Set">Set</a></td><td>
Sets all coefficients of the quaternion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Quaternion_SetRotation_1">SetRotation(Double, Vector3d)</a></td><td>
Sets the quaternion to cos(angle/2), sin(angle/2)*x, sin(angle/2)*y, sin(angle/2)*z where (x,y,z) is the unit vector parallel to axis. This is the unit quaternion that represents the rotation of angle about axis.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Quaternion_SetRotation">SetRotation(Plane, Plane)</a></td><td>
Sets the quaternion to the unit quaternion which rotates plane0.xaxis to plane1.xaxis, plane0.yaxis to plane1.yaxis, and plane0.zaxis to plane1.zaxis.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Quaternion_Unitize">Unitize</a></td><td>
Scales the quaternion's coordinates so that a*a + b*b + c*c + d*d = 1.</td></tr></table>&nbsp;
<a href="#quaternion-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Quaternion_op_Addition">Addition</a></td><td>
Adds two quaternions. 
This sums each quaternion coefficient with its correspondant and returns a new result quaternion.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Quaternion_op_Division">Division</a></td><td>
Divides all quaternion coefficients by a factor and returns a new quaternion with the result.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Quaternion_op_Equality">Equality</a></td><td>
Determines whether two quaternions have the same value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Quaternion_op_Inequality">Inequality</a></td><td>
Determines whether two quaternions have different values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Quaternion_op_Multiply">Multiply(Quaternion, Quaternion)</a></td><td>
Multiplies a quaternion with another one. 
Quaternion multiplication (Hamilton product) is not commutative.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Quaternion_op_Multiply_1">Multiply(Quaternion, Double)</a></td><td>
Multiplies (scales) all quaternion coefficients by a factor and returns a new quaternion with the result.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Quaternion_op_Multiply_2">Multiply(Quaternion, Int32)</a></td><td>
Multiplies (scales) all quaternion coefficients by a factor and returns a new quaternion with the result.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Quaternion_op_Multiply_3">Multiply(Quaternion, Single)</a></td><td>
Multiplies (scales) all quaternion coefficients by a factor and returns a new quaternion with the result.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Quaternion_op_Subtraction">Subtraction</a></td><td>
Subtracts a quaternion from another one. 
This computes the difference of each quaternion coefficient with its correspondant and returns a new result quaternion.</td></tr></table>&nbsp;
<a href="#quaternion-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />