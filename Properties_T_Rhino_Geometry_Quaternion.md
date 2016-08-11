# Quaternion Properties
 

The <a href="T_Rhino_Geometry_Quaternion">Quaternion</a> type exposes the following members.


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
<a href="#quaternion-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Quaternion">Quaternion Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />