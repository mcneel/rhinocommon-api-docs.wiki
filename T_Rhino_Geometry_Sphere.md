# Sphere Structure
 

Represents the plane and radius values of a sphere.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct Sphere : IEpsilonComparable<Sphere>
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure Sphere
	Implements IEpsilonComparable(Of Sphere)
```

The Sphere type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Sphere__ctor">Sphere(Plane, Double)</a></td><td>
Initializes a new sphere given the plane of the equator circle and radius.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Geometry_Sphere__ctor_1">Sphere(Point3d, Double)</a></td><td>
Initializes a new sphere given center point and radius.</td></tr></table>&nbsp;
<a href="#sphere-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Sphere_BoundingBox">BoundingBox</a></td><td>
Gets the world aligned boundingbox for this Sphere. If the Sphere is Invalid, an empty box is returned.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Sphere_Center">Center</a></td><td>
Gets or sets the center point of the sphere.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Sphere_Diameter">Diameter</a></td><td>
Gets or sets the diameter for this sphere.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Sphere_EquitorialPlane">EquitorialPlane</a></td><td>
Gets or sets the Equatorial plane for this sphere.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Sphere_IsValid">IsValid</a></td><td>
Gets a value that indicates whether the sphere is valid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Sphere_NorthPole">NorthPole</a></td><td>
Gets the point at the North Pole of the sphere. 
This is the parameterization singularity that can be obtained, at V value +Math.Pi/2.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Sphere_Radius">Radius</a></td><td>
Gets or sets the Radius for this sphere.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Sphere_SouthPole">SouthPole</a></td><td>
Gets the point at the South Pole of the sphere. 
This is the parameterization singularity that can be obtained, at V value -Math.Pi/2.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Sphere_Unset">Unset</a></td><td>
Gets a sphere with invalid members.</td></tr></table>&nbsp;
<a href="#sphere-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Sphere_ClosestParameter">ClosestParameter</a></td><td>
Finds the angle parameters on this sphere that are closest to a test point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Sphere_ClosestPoint">ClosestPoint</a></td><td>
Returns point on sphere that is closest to given point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Sphere_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">Equals</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Sphere_FitSphereToPoints">FitSphereToPoints</a></td><td>
Attempts to fit a sphere to a collection of points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Sphere_LatitudeDegrees">LatitudeDegrees</a></td><td>
Computes the parallel at a specific latitude angle. 
The angle is specified in degrees.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Sphere_LatitudeRadians">LatitudeRadians</a></td><td>
Computes the parallel at a specific latitude angle. 
The angle is specified in radians.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Sphere_LongitudeDegrees">LongitudeDegrees</a></td><td>
Computes the meridian at a specific longitude angle. 
The angle is specified in degrees.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Sphere_LongitudeRadians">LongitudeRadians</a></td><td>
Computes the meridian at a specific longitude angle. 
The angle is specified in radians.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Sphere_NormalAt">NormalAt</a></td><td>
Computes the normal at a specific angular location on the sphere.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Sphere_PointAt">PointAt</a></td><td>
Evaluates the sphere at specific longitude and latitude angles.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Sphere_Rotate">Rotate(Double, Vector3d)</a></td><td>
Rotates the sphere about the center point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Sphere_Rotate_1">Rotate(Double, Vector3d, Point3d)</a></td><td>
Rotates this sphere about a point and an axis.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Sphere_Rotate_2">Rotate(Double, Double, Vector3d)</a></td><td>
Rotates this sphere about the center point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Sphere_Rotate_3">Rotate(Double, Double, Vector3d, Point3d)</a></td><td>
Rotates this sphere about a point and an axis.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Sphere_ToBrep">ToBrep</a></td><td>
Converts this sphere is it Brep representation</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Sphere_ToNurbsSurface">ToNurbsSurface</a></td><td>
Converts this sphere to its NurbsSurface representation. This is synonymous with calling NurbsSurface.CreateFromSphere().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Sphere_ToRevSurface">ToRevSurface</a></td><td>
Converts this Sphere to a RevSurface representation. This is synonymous with calling RevSurface.CreateFromSphere().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Sphere_Transform">Transform</a></td><td>
Transforms this sphere. Note that non-similarity preserving transformations cannot be applied to a sphere as that would result in an ellipsoid.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Sphere_Translate">Translate</a></td><td>
Moves this sphere along a motion vector.</td></tr></table>&nbsp;
<a href="#sphere-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />