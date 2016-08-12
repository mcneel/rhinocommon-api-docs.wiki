# Point2f Structure
 

Represents the two coordinates of a point in two-dimensional space, using <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>-precision floating point numbers.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct Point2f : IEquatable<Point2f>, 
	IComparable<Point2f>, IComparable
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure Point2f
	Implements IEquatable(Of Point2f), IComparable(Of Point2f), 
	IComparable
```

The Point2f type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point2f__ctor">Point2f(Double, Double)</a></td><td>
Initializes a new two-dimensional point from two double-precision floating point numbers as coordinates. 
Coordinates will be internally converted to floating point numbers. This might cause precision loss.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point2f__ctor_1">Point2f(Single, Single)</a></td><td>
Initializes a new two-dimensional point from two components.</td></tr></table>&nbsp;
<a href="#point2f-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point2f_IsValid">IsValid</a></td><td>
Gets a value indicating whether this point is considered valid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Point2f_Unset">Unset</a></td><td>
Gets the standard unset point.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point2f_X">X</a></td><td>
Gets or sets the X (first) component of the vector.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Point2f_Y">Y</a></td><td>
Gets or sets the Y (second) component of the vector.</td></tr></table>&nbsp;
<a href="#point2f-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point2f_CompareTo">CompareTo</a></td><td>
Compares this Point2f with another Point2f. 
Coordinates evaluation priority is first X, then Y.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point2f_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point2f_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified System.Object is a Point2f and has the same values as the present point.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point2f_Equals">Equals(Point2f)</a></td><td>
Determines whether the specified Point2f has the same values as the present point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point2f_GetHashCode">GetHashCode</a></td><td>
Computes a hash number that represents the current point.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Point2f_ToString">ToString</a></td><td>
Constructs the string representation for the current point.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#point2f-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2f_op_Equality">Equality</a></td><td>
Determines whether two Point2f have equal values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2f_op_Explicit">Explicit(Point2d to Point2f)</a></td><td>
Converts a double-precision point in a single-precision point. Needs explicit casting to help retain precision.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2f_op_GreaterThan">GreaterThan</a></td><td>
Determines whether the first specified Point2f comes after (has superior sorting value than) the second point. 
Coordinates evaluation priority is first X, then Y.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2f_op_GreaterThanOrEqual">GreaterThanOrEqual</a></td><td>
Determines whether the first specified Point2f comes after (has superior sorting value than) the second point, or it is equal to it. 
Coordinates evaluation priority is first X, then Y.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2f_op_Inequality">Inequality</a></td><td>
Determines whether two Point2f have different values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2f_op_LessThan">LessThan</a></td><td>
Determines whether the first specified Point2f comes before (has inferior sorting value than) the second point. 
Coordinates evaluation priority is first X, then Y.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Point2f_op_LessThanOrEqual">LessThanOrEqual</a></td><td>
Determines whether the first specified Point2f comes before (has inferior sorting value than) the second point, or it is equal to it. 
Coordinates evaluation priority is first X, then Y.</td></tr></table>&nbsp;
<a href="#point2f-structure">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />