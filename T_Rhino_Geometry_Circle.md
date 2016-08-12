# Circle Structure
 

Represents a circle in 3D. 
The values used are a radius and an orthonormal frame of the plane containing the circle, with origin at the center.

The circle is parameterized by radians from 0 to 2 Pi given by

t -> center + cos(t)*radius*xaxis + sin(t)*radius*yaxis

where center, xaxis and yaxis define the orthonormal frame of the circle plane.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct Circle
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure Circle
```

The Circle type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Circle__ctor_6">Circle(Double)</a></td><td>
Initializes a circle with center (0,0,0) in the world XY plane.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Circle__ctor">Circle(Arc)</a></td><td>
Initializes a circle from an arc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Circle__ctor_2">Circle(Plane, Double)</a></td><td>
Initializes a circle on a plane with a given radius.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Circle__ctor_5">Circle(Point3d, Double)</a></td><td>
Initializes a circle parallel to the world XY plane with given center and radius.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Circle__ctor_1">Circle(Plane, Point3d, Double)</a></td><td>
Initializes a circle parallel to a given plane with given center and radius.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Circle__ctor_3">Circle(Point3d, Point3d, Point3d)</a></td><td>
Initializes a circle through three 3d points. The start/end of the circle is at point1.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Circle__ctor_4">Circle(Point3d, Vector3d, Point3d)</a></td><td>
Initializes a circle from two 3d points and a tangent at the first point. The start/end of the circle is at point "startPoint".</td></tr></table>&nbsp;
<a href="#circle-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Circle_BoundingBox">BoundingBox</a></td><td>
Gets the circle's 3d axis aligned bounding box.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Circle_Center">Center</a></td><td>
Gets or sets the center point of this circle.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Circle_Circumference">Circumference</a></td><td>
Gets or sets the circumference of this circle.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Circle_Diameter">Diameter</a></td><td>
Gets or sets the diameter (radius * 2.0) of this circle. Diameters should be positive values.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Circle_IsValid">IsValid</a></td><td>
A valid circle has radius larger than 0.0 and a base plane which is must also be valid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Circle_Normal">Normal</a></td><td>
Gets the normal vector for this circle.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Circle_Plane">Plane</a></td><td>
Gets or sets the plane of the circle.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Circle_Radius">Radius</a></td><td>
Gets or sets the radius of this circle. Radii should be positive values.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Circle_Unset">Unset</a></td><td>
Gets a circle with Unset components.</td></tr></table>&nbsp;
<a href="#circle-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Circle_ClosestParameter">ClosestParameter</a></td><td>
Gets the parameter on the circle which is closest to a test point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Circle_ClosestPoint">ClosestPoint</a></td><td>
Gets the point on the circle which is closest to a test point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Circle_DerivativeAt">DerivativeAt</a></td><td>
Determines the value of the Nth derivative at a parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Circle_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">Equals</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Circle_IsInPlane">IsInPlane</a></td><td>
Evaluates whether or not this circle is co-planar with a given plane.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Circle_PointAt">PointAt</a></td><td>
Circles use trigonometric parameterization: t -> center + cos(t)*radius*xaxis + sin(t)*radius*yaxis.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Circle_Reverse">Reverse</a></td><td>
Reverse the orientation of the circle. Changes the domain from [a,b] to [-b,-a].</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Circle_Rotate">Rotate(Double, Vector3d)</a></td><td>
Rotates the circle through a given angle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Circle_Rotate_1">Rotate(Double, Vector3d, Point3d)</a></td><td>
Rotates the circle through a given angle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Circle_Rotate_2">Rotate(Double, Double, Vector3d)</a></td><td>
Rotates the circle around an axis that starts at the base plane origin.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Circle_Rotate_3">Rotate(Double, Double, Vector3d, Point3d)</a></td><td>
Rotates the circle around an axis that starts at the provided point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Circle_TangentAt">TangentAt</a></td><td>
Circles use trigonometric parameterization: t -> center + cos(t)*radius*xaxis + sin(t)*radius*yaxis.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Circle_ToNurbsCurve">ToNurbsCurve()</a></td><td>
Constructs a nurbs curve representation of this circle. This amounts to the same as calling NurbsCurve.CreateFromCircle().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Circle_ToNurbsCurve_1">ToNurbsCurve(Int32, Int32)</a></td><td>
Create a uniform non-ratonal cubic NURBS approximation of a circle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Circle_Transform">Transform</a></td><td>
Transforms this circle using an xform matrix.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Circle_Translate">Translate</a></td><td>
Moves the circle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Circle_TryFitCircleTT">TryFitCircleTT</a></td><td>
Try to fit a circle to two curves using tangent relationships.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Circle_TryFitCircleTTT">TryFitCircleTTT</a></td><td>
Try to fit a circle to three curves using tangent relationships.</td></tr></table>&nbsp;
<a href="#circle-structure">Back to Top</a>

## Remarks
>An IsValid circle has positive radius and an IsValid plane defining the frame.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />