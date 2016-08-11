# ControlPoint Structure
 

Represents control-point geometry with three-dimensional position and weight.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct ControlPoint : IEpsilonComparable<ControlPoint>
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure ControlPoint
	Implements IEpsilonComparable(Of ControlPoint)
```

The ControlPoint type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_ControlPoint__ctor">ControlPoint(Point3d)</a></td><td>
Constructs a new unweighted control point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_ControlPoint__ctor_2">ControlPoint(Point4d)</a></td><td>
Constructs a new weighted control point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_ControlPoint__ctor_1">ControlPoint(Point3d, Double)</a></td><td>
Constructs a new weighted control point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_ControlPoint__ctor_3">ControlPoint(Double, Double, Double)</a></td><td>
Constructs a new unweighted control point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_ControlPoint__ctor_4">ControlPoint(Double, Double, Double, Double)</a></td><td>
Constructs a new weighted control point.</td></tr></table>&nbsp;
<a href="#controlpoint-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_ControlPoint_Location">Location</a></td><td>
Gets or sets the location of the control point. Internally, Rhino stores the location of a weighted control-point as a pre-multiplied coordinate, but RhinoCommon always provides Euclidean coordinates for control-points, regardless of weight.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_ControlPoint_Unset">Unset</a></td><td>
Gets the predefined unset control point.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_ControlPoint_Weight">Weight</a></td><td>
Gets or sets the weight of this control point.</td></tr></table>&nbsp;
<a href="#controlpoint-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_ControlPoint_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">Equals</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr></table>&nbsp;
<a href="#controlpoint-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />