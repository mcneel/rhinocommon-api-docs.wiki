# Vector3d Methods
 

The <a href="T_Rhino_Geometry_Vector3d">Vector3d</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_Add">Add</a></td><td>
Sums up two vectors. 
(Provided for languages that do not support operator overloading. You can use the + operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3d_CompareTo">CompareTo</a></td><td>
Compares this <a href="T_Rhino_Geometry_Vector3d">Vector3d</a> with another <a href="T_Rhino_Geometry_Vector3d">Vector3d</a>. 
Component evaluation priority is first X, then Y, then Z.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_CrossProduct">CrossProduct</a></td><td>
Computes the cross product (or vector product, or exterior product) of two vectors. 
This operation is not commutative.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3d_Divide">Divide</a></td><td>
Divides a <a href="T_Rhino_Geometry_Vector3d">Vector3d</a> by a number, having the effect of shrinking it. 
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
<a href="#vector3d-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector3d">Vector3d Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />