# Rectangle3d Structure
 

Represents the values of a plane and two intervals that form an oriented rectangle in three dimensions.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct Rectangle3d : IEpsilonComparable<Rectangle3d>
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure Rectangle3d
	Implements IEpsilonComparable(Of Rectangle3d)
```

The Rectangle3d type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Rectangle3d__ctor">Rectangle3d(Plane, Interval, Interval)</a></td><td>
Initializes a new rectangle from dimensions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Rectangle3d__ctor_1">Rectangle3d(Plane, Point3d, Point3d)</a></td><td>
Initializes a new rectangle from a base plane and two corner points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Rectangle3d__ctor_2">Rectangle3d(Plane, Double, Double)</a></td><td>
Initializes a new rectangle from width and height.</td></tr></table>&nbsp;
<a href="#rectangle3d-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Rectangle3d_Area">Area</a></td><td>
Gets the unsigned Area of the rectangle.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Rectangle3d_BoundingBox">BoundingBox</a></td><td>
Gets the world aligned boundingbox for this rectangle.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Rectangle3d_Center">Center</a></td><td>
Gets the point in the center of the rectangle.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Rectangle3d_Circumference">Circumference</a></td><td>
Gets the circumference of the rectangle.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Rectangle3d_Height">Height</a></td><td>
Gets the signed height of the rectangle. If the Y dimension is decreasing, the height will be negative.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Rectangle3d_IsValid">IsValid</a></td><td>
Gets a value indicating whether or not this is a valid rectangle. A rectangle is considered to be valid when the base plane and both dimensions are valid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Rectangle3d_Plane">Plane</a></td><td>
Gets or sets the base plane of the rectangle.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Rectangle3d_Unset">Unset</a></td><td>
Gets a rectangle with Unset components.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Rectangle3d_Width">Width</a></td><td>
Gets the signed width of the rectangle. If the X dimension is decreasing, the width will be negative.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Rectangle3d_X">X</a></td><td>
Gets or sets the dimensions of the rectangle along the base plane X-Axis (i.e. the width).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Rectangle3d_Y">Y</a></td><td>
Gets or sets the dimensions of the rectangle along the base plane Y-Axis (i.e. the height).</td></tr></table>&nbsp;
<a href="#rectangle3d-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Rectangle3d_ClosestPoint">ClosestPoint(Point3d)</a></td><td>
Gets the point on the rectangle that is closest to a test-point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Rectangle3d_ClosestPoint_1">ClosestPoint(Point3d, Boolean)</a></td><td>
Gets the point on the rectangle that is closest to a test-point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Rectangle3d_Contains">Contains(Point3d)</a></td><td>
Determines if a point is included in this rectangle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Rectangle3d_Contains_1">Contains(Double, Double)</a></td><td>
Determines if two plane parameters are included in this rectangle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Rectangle3d_Corner">Corner</a></td><td>
Gets the corner at the given index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Rectangle3d_CreateFromPolyline">CreateFromPolyline(IEnumerable(Point3d))</a></td><td>
Attempts to create a rectangle from a polyline. In order for the polyline to qualify as a rectangle, it must have 4 or 5 corner points (i.e. it need not be closed).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Rectangle3d_CreateFromPolyline_1">CreateFromPolyline(IEnumerable(Point3d), Double, Double)</a></td><td>
Attempts to create a Rectangle from a Polyline. In order for a polyline to qualify as a rectangle, it must have 4 or 5 corner points (i.e. it need not be closed). 
This overload also returns deviations.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Rectangle3d_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">Equals</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Rectangle3d_MakeIncreasing">MakeIncreasing</a></td><td>
Ensures the X and Y dimensions are increasing or singleton intervals.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Rectangle3d_PointAt">PointAt(Double)</a></td><td>
Gets a point along the rectangle boundary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Rectangle3d_PointAt_1">PointAt(Double, Double)</a></td><td>
Gets a point in Rectangle space.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Rectangle3d_RecenterPlane_1">RecenterPlane(Int32)</a></td><td>
Recenters the base plane on one of the corners.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Rectangle3d_RecenterPlane">RecenterPlane(Point3d)</a></td><td>
Recenters the base plane on a new origin.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Rectangle3d_ToNurbsCurve">ToNurbsCurve</a></td><td>
Constructs a nurbs curve representation of this rectangle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Rectangle3d_ToPolyline">ToPolyline</a></td><td>
Constructs a polyline from this rectangle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Rectangle3d_Transform">Transform</a></td><td>
Transforms this rectangle. Note that rectangles cannot be skewed or tapered.</td></tr></table>&nbsp;
<a href="#rectangle3d-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />