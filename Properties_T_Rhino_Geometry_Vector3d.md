# Vector3d Properties
 

The <a href="T_Rhino_Geometry_Vector3d">Vector3d</a> type exposes the following members.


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
<a href="#vector3d-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector3d">Vector3d Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />