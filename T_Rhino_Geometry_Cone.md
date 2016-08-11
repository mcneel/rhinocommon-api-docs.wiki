# Cone Structure
 

Represents the center plane, radius and height values in a right circular cone.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct Cone : IEpsilonComparable<Cone>
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure Cone
	Implements IEpsilonComparable(Of Cone)
```

The Cone type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Cone__ctor">Cone</a></td><td>
Initializes a new cone with a specified base plane, height and radius.</td></tr></table>&nbsp;
<a href="#cone-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Cone_ApexPoint">ApexPoint</a></td><td>
Point at tip of the cone.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Cone_Axis">Axis</a></td><td>
Unit vector axis of cone.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Cone_BasePoint">BasePoint</a></td><td>
Center of base circle.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Cone_Height">Height</a></td><td>
Gets or sets the height of the circular right cone.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Cone_IsValid">IsValid</a></td><td>
true if plane is valid, height is not zero and radius is not zero.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Cone_Plane">Plane</a></td><td>
Gets or sets the base plane of the cone. The apex of the cone is at the plane's origin.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Cone_Radius">Radius</a></td><td>
Gets or sets the radius of the cone.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Cone_Unset">Unset</a></td><td>
Gets an invalid Cone.</td></tr></table>&nbsp;
<a href="#cone-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Cone_AngleInDegrees">AngleInDegrees</a></td><td>
Computes the angle (in degrees) between the axis and the side of the cone. The angle and the height have the same sign.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Cone_AngleInRadians">AngleInRadians</a></td><td>
Computes the angle (in radians) between the axis and the side of the cone. The angle and the height have the same sign.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Cone_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">Equals</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Cone_ToBrep">ToBrep</a></td><td>
Gets a Brep representation of the cone with a single face for the cone, an edge along the cone seam, and vertices at the base and apex ends of this seam edge. The optional cap is a single face with one circular edge starting and ending at the base vertex.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Cone_ToNurbsSurface">ToNurbsSurface</a></td><td>
Constructs a Nurbs surface representation of this Cone. This is synonymous with calling NurbsSurface.CreateFromCone().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Cone_ToRevSurface">ToRevSurface</a></td><td>
Constructs a RevSurface representation of this Cone. This is synonymous with calling RevSurface.CreateFromCone().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr></table>&nbsp;
<a href="#cone-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />