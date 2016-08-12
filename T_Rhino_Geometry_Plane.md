# Plane Structure
 

Represents the value of a center point and two axes in a plane in three dimensions.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct Plane : IEquatable<Plane>
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure Plane
	Implements IEquatable(Of Plane)
```

The Plane type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane__ctor">Plane(Plane)</a></td><td>
Copy constructor. 
This is nothing special and performs the same as assigning to another variable.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Plane__ctor_2">Plane(Point3d, Vector3d)</a></td><td>
Constructs a plane from a point and a normal vector.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Plane__ctor_1">Plane(Point3d, Point3d, Point3d)</a></td><td>
Initializes a plane from three non-colinear points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane__ctor_3">Plane(Point3d, Vector3d, Vector3d)</a></td><td>
Constructs a plane from a point and two vectors in the plane.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane__ctor_4">Plane(Double, Double, Double, Double)</a></td><td>
Constructs a plane from an equation ax+by+cz=d.</td></tr></table>&nbsp;
<a href="#plane-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Plane_IsValid">IsValid</a></td><td>
Gets a value indicating whether or not this is a valid plane. A plane is considered to be valid when all fields contain reasonable information and the equation jibes with point and zaxis.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Plane_Normal">Normal</a></td><td>
Gets the normal of this plane. This is essentially the ZAxis of the plane.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Plane_Origin">Origin</a></td><td>
Gets or sets the origin point of this plane.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Plane_OriginX">OriginX</a></td><td>
Gets or sets the X coordinate of the origin of this plane.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Plane_OriginY">OriginY</a></td><td>
Gets or sets the Y coordinate of the origin of this plane.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Plane_OriginZ">OriginZ</a></td><td>
Gets or sets the Z coordinate of the origin of this plane.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Plane_Unset">Unset</a></td><td>
Gets a plane that contains Unset origin and axis vectors.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Plane_WorldXY">WorldXY</a></td><td>
plane coincident with the World XY plane.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Plane_WorldYZ">WorldYZ</a></td><td>
plane coincident with the World YZ plane.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Plane_WorldZX">WorldZX</a></td><td>
plane coincident with the World ZX plane.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Plane_XAxis">XAxis</a></td><td>
Gets or sets the X axis vector of this plane.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Plane_YAxis">YAxis</a></td><td>
Gets or sets the Y axis vector of this plane.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Plane_ZAxis">ZAxis</a></td><td>
Gets or sets the Z axis vector of this plane.</td></tr></table>&nbsp;
<a href="#plane-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Plane_ClosestParameter">ClosestParameter</a></td><td>
Gets the parameters of the point on the plane closest to a test point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_ClosestPoint">ClosestPoint</a></td><td>
Gets the point on the plane closest to a test point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Plane_DistanceTo_1">DistanceTo(Point3d)</a></td><td>
Returns the signed distance from testPoint to its projection onto this plane. If the point is below the plane, a negative distance is returned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_DistanceTo">DistanceTo(BoundingBox, Double, Double)</a></td><td>
Returns the signed minimum and maximum distances from bbox to this plane.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_Equals_1">Equals(Object)</a></td><td>
Determines if an object is a plane and has the same components as this plane.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_Equals">Equals(Plane)</a></td><td>
Determines if another plane has the same components as this plane.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_ExtendThroughBox">ExtendThroughBox(BoundingBox, Interval, Interval)</a></td><td>
Extends this plane through a bounding box.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_ExtendThroughBox_1">ExtendThroughBox(Box, Interval, Interval)</a></td><td>
Extend this plane through a Box.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Plane_FitPlaneToPoints">FitPlaneToPoints(IEnumerable(Point3d), Plane)</a></td><td>
Fit a plane through a collection of points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Plane_FitPlaneToPoints_1">FitPlaneToPoints(IEnumerable(Point3d), Plane, Double)</a></td><td>
Fit a plane through a collection of points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_Flip">Flip</a></td><td>
Flip this plane by swapping out the X and Y axes and inverting the Z axis.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_GetHashCode">GetHashCode</a></td><td>
Gets a non-unique hashing code for this entity.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_GetPlaneEquation">GetPlaneEquation</a></td><td>
Gets the plane equation for this plane in the format of Ax+By+Cz+D=0.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_PointAt">PointAt(Double, Double)</a></td><td>
Evaluate a point on the plane.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_PointAt_1">PointAt(Double, Double, Double)</a></td><td>
Evaluate a point on the plane.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_RemapToPlaneSpace">RemapToPlaneSpace</a></td><td>
Convert a point from World space coordinates into Plane space coordinates.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_Rotate">Rotate(Double, Vector3d)</a></td><td>
Rotate the plane about its origin point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_Rotate_1">Rotate(Double, Vector3d, Point3d)</a></td><td>
Rotate the plane about a custom anchor point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_Rotate_2">Rotate(Double, Double, Vector3d)</a></td><td>
Rotate the plane about its origin point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_Rotate_3">Rotate(Double, Double, Vector3d, Point3d)</a></td><td>
Rotate the plane about a custom anchor point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_ToString">ToString</a></td><td>
Constructs the string representation of this plane.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_Transform">Transform</a></td><td>
Transform the plane with a Transformation matrix.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_Translate">Translate</a></td><td>
Translate (move) the plane along a vector.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_UpdateEquation">UpdateEquation</a></td><td>
Update Equations</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Plane_ValueAt">ValueAt</a></td><td>
Get the value of the plane equation at the point.</td></tr></table>&nbsp;
<a href="#plane-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Plane_op_Equality">Equality</a></td><td>
Determines if two planes are equal.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Plane_op_Inequality">Inequality</a></td><td>
Determines if two planes are different.</td></tr></table>&nbsp;
<a href="#plane-structure">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />