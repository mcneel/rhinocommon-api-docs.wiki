# Arc Structure
 

Represents the value of a plane, two angles and a radius in a subcurve of a three-dimensional circle. 
The curve is parameterized by an angle expressed in radians. For an IsValid arc the total subtended angle AngleRadians() = Domain()(1) - Domain()(0) must satisfy 0 < AngleRadians() < 2*Pi

The parameterization of the Arc is inherited from the Circle it is derived from. In particular

t -> center + cos(t)*radius*xaxis + sin(t)*radius*yaxis

where xaxis and yaxis, (part of Circle.Plane) form an othonormal frame of the plane containing the circle.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct Arc : IEquatable<Arc>
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure Arc
	Implements IEquatable(Of Arc)
```

The Arc type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc__ctor">Arc(Circle, Interval)</a></td><td>
Initializes a new instance of an arc from a base circle and an interval of angles.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc__ctor_1">Arc(Circle, Double)</a></td><td>
Initializes a new instance of an arc from a base circle and an angle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc__ctor_3">Arc(Plane, Double, Double)</a></td><td>
Initializes a new arc from a base plane, a radius value and an angle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc__ctor_4">Arc(Point3d, Point3d, Point3d)</a></td><td>
Initializes a new arc through three points. If the points are coincident or colinear, this will result in an Invalid arc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc__ctor_5">Arc(Point3d, Vector3d, Point3d)</a></td><td>
Initializes a new arc from end points and a tangent vector. If the tangent is parallel with the endpoints this will result in an Invalid arc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc__ctor_6">Arc(Point3d, Double, Double)</a></td><td>
Initializes a new horizontal arc at the given center point, with a custom radius and angle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc__ctor_2">Arc(Plane, Point3d, Double, Double)</a></td><td>
Initializes a new aligned arc at the given center point, with a custom radius and angle.</td></tr></table>&nbsp;
<a href="#arc-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Arc_Angle">Angle</a></td><td>
Gets or sets the sweep -or subtended- angle (in Radians) for this arc segment.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Arc_AngleDegrees">AngleDegrees</a></td><td>
Gets or sets the sweep -or subtended- angle (in Radians) for this arc segment.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Arc_AngleDomain">AngleDomain</a></td><td>
Gets or sets the angle domain (in Radians) of this arc.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Arc_Center">Center</a></td><td>
Gets or sets the center point for this arc.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Arc_Circumference">Circumference</a></td><td>
Gets the circumference of the circle that is coincident with this arc.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Arc_Diameter">Diameter</a></td><td>
Gets or sets the Diameter of this arc.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Arc_EndAngle">EndAngle</a></td><td>
Gets or sets the end angle (in Radians) for this arc segment.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Arc_EndAngleDegrees">EndAngleDegrees</a></td><td>
Gets or sets the end angle (in Radians) for this arc segment.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Arc_EndPoint">EndPoint</a></td><td>
Gets the end point of the arc.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Arc_IsCircle">IsCircle</a></td><td>
Gets a value indicating whether or not this arc is a complete circle.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Arc_IsValid">IsValid</a></td><td>
Gets a value indicating whether or not this arc is valid. Detail: Radius>0 and 0<AngleRadians()<=2*Math.Pi.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Arc_Length">Length</a></td><td>
Gets the length of the arc. (Length = Radius * (subtended angle in radians)).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Arc_MidPoint">MidPoint</a></td><td>
Gets the mid-point of the arc.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Arc_Plane">Plane</a></td><td>
Gets or sets the plane in which this arc lies.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Arc_Radius">Radius</a></td><td>
Gets or sets the radius of this arc.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Arc_StartAngle">StartAngle</a></td><td>
Gets or sets the start angle (in Radians) for this arc segment.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Arc_StartAngleDegrees">StartAngleDegrees</a></td><td>
Gets or sets the start angle (in Radians) for this arc segment.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Arc_StartPoint">StartPoint</a></td><td>
Gets the start point of the arc.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Arc_Unset">Unset</a></td><td>
Gets an Arc with Unset components.</td></tr></table>&nbsp;
<a href="#arc-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_BoundingBox">BoundingBox</a></td><td>
Computes the 3D axis aligned bounding box for this arc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_ClosestParameter">ClosestParameter</a></td><td>
Gets parameter on the arc closest to a test point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_ClosestPoint">ClosestPoint</a></td><td>
Computes the point on an arc that is closest to a test point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_Equals_1">Equals(Object)</a></td><td>
Determines whether another object is an arc and has the same value as this arc.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_Equals">Equals(Arc)</a></td><td>
Determines whether another arc has the same value as this arc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_GetHashCode">GetHashCode</a></td><td>
Computes a hash code for the present arc.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_PointAt">PointAt</a></td><td>
Gets the point at the given arc parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_Reverse">Reverse</a></td><td>
Reverses the orientation of the arc. Changes the domain from [a,b] to [-b,-a].</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_TangentAt">TangentAt</a></td><td>
Gets the tangent at the given parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_ToNurbsCurve">ToNurbsCurve()</a></td><td>
Initializes a nurbs curve representation of this arc. This amounts to the same as calling NurbsCurve.CreateFromArc().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_ToNurbsCurve_1">ToNurbsCurve(Int32, Int32)</a></td><td>
Create a uniform non-ratonal cubic NURBS approximation of an arc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_Transform">Transform</a></td><td>
Transforms the arc using a Transformation matrix.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Arc_Trim">Trim</a></td><td>
Sets arc's angle domain (in radians) as a subdomain of the circle.</td></tr></table>&nbsp;
<a href="#arc-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Arc_op_Equality">Equality</a></td><td>
Determines whether two arcs have equal values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Arc_op_Inequality">Inequality</a></td><td>
Determines whether two arcs have different values.</td></tr></table>&nbsp;
<a href="#arc-structure">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />