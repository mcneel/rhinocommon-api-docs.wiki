# Vector3f Methods
 

The <a href="T_Rhino_Geometry_Vector3f">Vector3f</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_Add">Add(Point3f, Vector3f)</a></td><td>
Sums up a point and a vector, and returns a new point. 
(Provided for languages that do not support operator overloading. You can use the + operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_Add_1">Add(Vector3f, Vector3f)</a></td><td>
Sums up two vectors. 
(Provided for languages that do not support operator overloading. You can use the + operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector3f_CompareTo">CompareTo</a></td><td>
Compares this <a href="T_Rhino_Geometry_Vector3f">Vector3f</a> with another <a href="T_Rhino_Geometry_Vector3f">Vector3f</a>. 
Component evaluation priority is first X, then Y, then Z.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_CrossProduct">CrossProduct</a></td><td>
Computes the cross product (or vector product, or exterior product) of two vectors. 
This operation is not commutative.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_Divide">Divide(Vector3f, Double)</a></td><td>
Divides a <a href="T_Rhino_Geometry_Vector3f">Vector3f</a> by a number, having the effect of shrinking it, t times. 
(Provided for languages that do not support operator overloading. You can use the / operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector3f_Divide_1">Divide(Vector3f, Single)</a></td><td>
Divides a <a href="T_Rhino_Geometry_Vector3f">Vector3f</a> by a number, having the effect of shrinking it, t times. 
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
Multiplies two <a href="T_Rhino_Geometry_Vector3f">Vector3f</a> together, returning the dot (internal) product of the two. This is not the cross product. 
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
<a href="#vector3f-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector3f">Vector3f Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />