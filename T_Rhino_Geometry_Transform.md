# Transform Structure
 

Represents the values in a 4x4 transform matrix. 
This is parallel to C++ ON_Xform.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct Transform : IComparable<Transform>, 
	IEquatable<Transform>
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure Transform
	Implements IComparable(Of Transform), IEquatable(Of Transform)
```

The Transform type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Transform__ctor">Transform</a></td><td>
Initializes a new transform matrix with a specified value along the diagonal.</td></tr></table>&nbsp;
<a href="#transform-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_Determinant">Determinant</a></td><td>
The determinant of this 4x4 matrix.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Transform_Identity">Identity</a></td><td>
Gets a new identity transform matrix. An identity matrix defines no transformation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_IsIdentity">IsIdentity</a></td><td>
Return true if this Transform is the identity transform</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_IsValid">IsValid</a></td><td>
Gets a value indicating whether or not this Transform is a valid matrix. A valid transform matrix is not allowed to have any invalid numbers.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_Item">Item</a></td><td>
Gets or sets the matrix value at the given row and column indixes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M00">M00</a></td><td>
Gets or sets this[0,0].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M01">M01</a></td><td>
Gets or sets this[0,1].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M02">M02</a></td><td>
Gets or sets this[0,2].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M03">M03</a></td><td>
Gets or sets this[0,3].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M10">M10</a></td><td>
Gets or sets this[1,0].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M11">M11</a></td><td>
Gets or sets this[1,1].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M12">M12</a></td><td>
Gets or sets this[1,2].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M13">M13</a></td><td>
Gets or sets this[1,3].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M20">M20</a></td><td>
Gets or sets this[2,0].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M21">M21</a></td><td>
Gets or sets this[2,1].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M22">M22</a></td><td>
Gets or sets this[2,2].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M23">M23</a></td><td>
Gets or sets this[2,3].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M30">M30</a></td><td>
Gets or sets this[3,0].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M31">M31</a></td><td>
Gets or sets this[3,1].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M32">M32</a></td><td>
Gets or sets this[3,2].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_M33">M33</a></td><td>
Gets or sets this[3,3].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Transform_SimilarityType">SimilarityType</a></td><td>
Gets a value indicating whether or not the Transform maintains similarity. The easiest way to think of Similarity is that any circle, when transformed, remains a circle. Whereas a non-similarity Transform deforms circles into ellipses.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Transform_Unset">Unset</a></td><td>
Gets an XForm filled with RhinoMath.UnsetValue.</td></tr></table>&nbsp;
<a href="#transform-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Transform_ChangeBasis">ChangeBasis(Plane, Plane)</a></td><td>
Computes a change of basis transformation. A basis change is essentially a remapping of geometry from one coordinate system to another.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Transform_ChangeBasis_1">ChangeBasis(Vector3d, Vector3d, Vector3d, Vector3d, Vector3d, Vector3d)</a></td><td>
Computes a change of basis transformation. A basis change is essentially a remapping of geometry from one coordinate system to another.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Transform_CompareTo">CompareTo</a></td><td>
Compares this transform with another transform. 
M33 has highest value, then M32, etc..</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Transform_Equals_1">Equals(Object)</a></td><td>
Determines if another object is a transform and its value equals this transform value.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Transform_Equals">Equals(Transform)</a></td><td>
Determines if another transform equals this transform value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Transform_GetHashCode">GetHashCode</a></td><td>
Gets a non-unique hashing code for this transform.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Transform_Mirror">Mirror(Plane)</a></td><td>
Constructs a new Mirror transformation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Transform_Mirror_1">Mirror(Point3d, Vector3d)</a></td><td>
Create mirror transformation matrix The mirror transform maps a point Q to Q - (2*(Q-P)oN)*N, where P = pointOnMirrorPlane and N = normalToMirrorPlane.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Transform_Multiply">Multiply</a></td><td>
Multiplies (combines) two transformations. 
This is the same as the * operator between two transformations.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Transform_PlanarProjection">PlanarProjection</a></td><td>
Constructs a projection transformation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Transform_PlaneToPlane">PlaneToPlane</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Transform_ProjectAlong">ProjectAlong</a></td><td>
Construct a projection onto a plane along a specific direction.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Transform_Rotation_2">Rotation(Double, Point3d)</a></td><td>
Constructs a new rotation transformation with specified angle and rotation center.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Transform_Rotation_3">Rotation(Double, Vector3d, Point3d)</a></td><td>
Constructs a new rotation transformation with specified angle, rotation center and rotation axis.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Transform_Rotation">Rotation(Vector3d, Vector3d, Point3d)</a></td><td>
Constructs a new rotation transformation with start and end directions and rotation center.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Transform_Rotation_4">Rotation(Double, Double, Vector3d, Point3d)</a></td><td>
Constructs a new rotation transformation with specified angle, rotation center and rotation axis.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Transform_Rotation_1">Rotation(Vector3d, Vector3d, Vector3d, Vector3d, Vector3d, Vector3d)</a></td><td>
Constructs a transformation that maps X0 to X1, Y0 to Y1, Z0 to Z1.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Transform_Scale_1">Scale(Point3d, Double)</a></td><td>
Constructs a new uniform scaling transformation with a specified scaling anchor point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Transform_Scale">Scale(Plane, Double, Double, Double)</a></td><td>
Constructs a new non-uniform scaling transformation with a specified scaling anchor point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Transform_Shear">Shear</a></td><td>
Constructs a Shear transformation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Transform_ToFloatArray">ToFloatArray</a></td><td>
Return the matrix as a linear array of 16 float values</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Transform_ToString">ToString</a></td><td>
Returns a string representation of this transform.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Transform_TransformBoundingBox">TransformBoundingBox</a></td><td>
Computes a new boundingbox that is the smallest axis aligned boundingbox that contains the transformed result of its 8 original corner points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Transform_TransformList">TransformList</a></td><td>
Given a list, an array or any enumerable set of points, computes a new array of tranformed points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Transform_Translation">Translation(Vector3d)</a></td><td>
Constructs a new translation (move) transformation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Transform_Translation_1">Translation(Double, Double, Double)</a></td><td>
Constructs a new translation (move) tranformation. Right column is (dx, dy, dz, 1.0).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Transform_Transpose">Transpose</a></td><td>
Flip row/column values</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Transform_TryGetInverse">TryGetInverse</a></td><td>
Attempts to get the inverse transform of this transform.</td></tr></table>&nbsp;
<a href="#transform-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Transform_op_Equality">Equality</a></td><td>
Determines if two transformations are equal in value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Transform_op_Inequality">Inequality</a></td><td>
Determines if two transformations are different in value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Transform_op_Multiply">Multiply(Transform, Point3d)</a></td><td>
Multiplies a transformation by a point and gets a new point.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Transform_op_Multiply_1">Multiply(Transform, Transform)</a></td><td>
Multiplies (combines) two transformations.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Transform_op_Multiply_2">Multiply(Transform, Vector3d)</a></td><td>
Multiplies a transformation by a vector and gets a new vector.</td></tr></table>&nbsp;
<a href="#transform-structure">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />