# Point4d Structure
 

Represents the four coordinates of a point in four-dimensional space. 
The W (fourth) dimension is often considered the weight of the point as seen in 3D space.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct Point4d : ISerializable, IEquatable<Point4d>, 
	IEpsilonComparable<Point4d>
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure Point4d
	Implements ISerializable, IEquatable(Of Point4d), 
	IEpsilonComparable(Of Point4d)
```

The Point4d type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point4d__ctor">Point4d(Point3d)</a></td><td>
Initializes a new instance of the Point4d class from the coordinates of a point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point4d__ctor_1">Point4d(Double, Double, Double, Double)</a></td><td>
Initializes a new instance of the Point4d class based on coordinates.</td></tr></table>&nbsp;
<a href="#point4d-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Point4d_Unset">Unset</a></td><td>
Gets the value of a point with all coordinates set as RhinoMath.UnsetValue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point4d_W">W</a></td><td>
Gets or sets the W (fourth) coordinate -or weight- of this point.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point4d_X">X</a></td><td>
Gets or sets the X (first) coordinate of this point.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point4d_Y">Y</a></td><td>
Gets or sets the Y (second) coordinate of this point.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point4d_Z">Z</a></td><td>
Gets or sets the Z (third) coordinate of this point.</td></tr></table>&nbsp;
<a href="#point4d-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point4d_Add">Add</a></td><td>
Sums two Point4d together. 
(Provided for languages that do not support operator overloading. You can use the + operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point4d_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point4d_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified System.Object is Point4d and has same coordinates as the present point.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point4d_Equals">Equals(Point4d)</a></td><td>
Determines whether the specified point has same value as the present point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point4d_GetHashCode">GetHashCode</a></td><td>
Computes the hash code for the present point.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point4d_Multiply">Multiply</a></td><td>
Multiplies a point by a number. 
(Provided for languages that do not support operator overloading. You can use the * operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point4d_Subtract">Subtract</a></td><td>
Subtracts the second point from the first point. 
(Provided for languages that do not support operator overloading. You can use the - operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr></table>&nbsp;
<a href="#point4d-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point4d_op_Addition">Addition</a></td><td>
Sums two Point4d together.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point4d_op_Equality">Equality</a></td><td>
Determines whether two Point4d have equal values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point4d_op_Inequality">Inequality</a></td><td>
Determines whether two Point4d have different values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point4d_op_Multiply">Multiply(Point4d, Point4d)</a></td><td>
Multiplies two Point4d together, returning the dot (internal) product of the two. This is not the cross product.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point4d_op_Multiply_1">Multiply(Point4d, Double)</a></td><td>
Multiplies a point by a number.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point4d_op_Subtraction">Subtraction</a></td><td>
Subtracts the second point from the first point.</td></tr></table>&nbsp;
<a href="#point4d-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />