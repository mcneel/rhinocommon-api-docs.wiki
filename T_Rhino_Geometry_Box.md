# Box Structure
 

Represents the value of a plane and three intervals in an orthogonal, oriented box that is not necessarily parallel to the world Y, X, Z axes.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct Box : IEpsilonComparable<Box>
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure Box
	Implements IEpsilonComparable(Of Box)
```

The Box type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box__ctor">Box(BoundingBox)</a></td><td>
Initializes a new Box that mimics a BoundingBox struct. 
The orientation plane of the Box is coincident with the World XY plane.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box__ctor_1">Box(Plane, BoundingBox)</a></td><td>
Initializes a world aligned box from a base plane and a boundingbox.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box__ctor_2">Box(Plane, GeometryBase)</a></td><td>
Initializes a box that contains a generic piece of geometry. This box will be aligned with an arbitrary plane.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box__ctor_4">Box(Plane, IEnumerable(Point3d))</a></td><td>
Initializes the smallest box that contains a set of points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box__ctor_3">Box(Plane, Interval, Interval, Interval)</a></td><td>
Initializes a new box from a base Plane and three Intervals.</td></tr></table>&nbsp;
<a href="#box-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Box_Area">Area</a></td><td>
Gets the total surface area of this box.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Box_BoundingBox">BoundingBox</a></td><td>
Gets the world axis aligned Bounding box for this oriented box.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Box_Center">Center</a></td><td>
Gets the point that is in the center of the box.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Box_Empty">Empty</a></td><td>
Empty Box. Empty boxes are considered to be invalid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Box_IsValid">IsValid</a></td><td>
Gets the validity of this Box. Boxes are invalid when the base plane or any of the dimension intervals are invalid or decreasing.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Box_Plane">Plane</a></td><td>
Gets or sets the orientation plane for this Box.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Box_Unset">Unset</a></td><td>
Gets a Box whose base plane and axis dimensions are all Unset.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Box_Volume">Volume</a></td><td>
Gets the total volume of this box.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Box_X">X</a></td><td>
Gets or sets the Interval that describes the dimension of the Box along the orientation plane X-Axis. Otherwise known as the Width of the Box.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Box_Y">Y</a></td><td>
Gets or sets the Interval that describes the dimension of the Box along the orientation plane Y-Axis. Otherwise known as the Depth of the Box.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Box_Z">Z</a></td><td>
Gets or sets the Interval that describes the dimension of the Box along the orientation plane Z-Axis. Otherwise known as the Height of the Box.</td></tr></table>&nbsp;
<a href="#box-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_ClosestPoint">ClosestPoint</a></td><td>
Finds the closest point on or in the Box. The box should be Valid for this to work.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_Contains">Contains(BoundingBox)</a></td><td>
Test a boundingbox for Box inclusion. This is the same as calling Contains(box,false)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_Contains_2">Contains(Box)</a></td><td>
Test a box for Box inclusion. This is the same as calling Contains(box,false)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_Contains_4">Contains(Point3d)</a></td><td>
Determines whether a point is included in this box. This is the same as calling Contains(point,false)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_Contains_1">Contains(BoundingBox, Boolean)</a></td><td>
Test a boundingbox for Box inclusion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_Contains_3">Contains(Box, Boolean)</a></td><td>
Test a box for Box inclusion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_Contains_5">Contains(Point3d, Boolean)</a></td><td>
Determines whether a point is included in this box.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">Equals</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_FurthestPoint">FurthestPoint</a></td><td>
Finds the furthest point on the Box. The Box should be Valid for this to work properly.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_GetCorners">GetCorners</a></td><td>
Gets an array of the 8 corner points of this box.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_Inflate">Inflate(Double)</a></td><td>
Inflates the box by a given offset in each direction. Inflating with negative amounts may result in decreasing boxes. InValid boxes cannot be inflated.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_Inflate_1">Inflate(Double, Double, Double)</a></td><td>
Inflates the box by a given offset in each direction. Inflating with negative amounts may result in decreasing boxes. InValid boxes cannot be inflated.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_MakeValid">MakeValid</a></td><td>
Attempts to make the Box valid. This is not always possible.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_PointAt">PointAt</a></td><td>
Evaluates the box volume at the given unitized parameters. 
The box has idealized side length of 1x1x1.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_RepositionBasePlane">RepositionBasePlane</a></td><td>
Repositions the origin of the Base plane for this box without affecting the physical dimensions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_ToBrep">ToBrep</a></td><td>
Constructs a brep representation of this box.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_Transform">Transform</a></td><td>
Transforms this Box using a Transformation matrix. If the Transform does not preserve Similarity, the dimensions of the resulting box cannot be trusted.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Box_Union">Union</a></td><td>
Constructs a union between this Box and the given point. This grows the box in directions so it contains the point.</td></tr></table>&nbsp;
<a href="#box-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />