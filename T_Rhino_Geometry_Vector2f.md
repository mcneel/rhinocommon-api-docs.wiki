# Vector2f Structure
 

Represents the two components of a vector in two-dimensional space, using <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>-precision floating point numbers.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct Vector2f : IEquatable<Vector2f>, 
	IComparable<Vector2f>, IComparable
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure Vector2f
	Implements IEquatable(Of Vector2f), IComparable(Of Vector2f), 
	IComparable
```

The Vector2f type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Vector2f_X">X</a></td><td>
Gets or sets the X (first) component of this vector.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Vector2f_Y">Y</a></td><td>
Gets or sets the Y (second) component of this vector.</td></tr></table>&nbsp;
<a href="#vector2f-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector2f_CompareTo">CompareTo</a></td><td>
Compares this Vector2f with another Vector2f. 
Components evaluation priority is first X, then Y.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector2f_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are withing epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector2f_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified System.Object is a Vector2f and has the same values as the present vector.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector2f_Equals">Equals(Vector2f)</a></td><td>
Determines whether the specified vector has the same values as the present vector.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector2f_GetHashCode">GetHashCode</a></td><td>
Computes a hash number that represents the current vector.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2f_Multiply">Multiply</a></td><td>
Multiplies two Vector2f together, returning the dot (internal) product of the two. 
(Provided for languages that do not support operator overloading. You can use the * operator otherwise)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Vector2f_ToString">ToString</a></td><td>
Constructs the string representation of the current vector.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#vector2f-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2f_op_Equality">Equality</a></td><td>
Determines whether two vectors have equal values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2f_op_GreaterThan">GreaterThan</a></td><td>
Determines whether the first specified vector comes after (has superior sorting value than) the second vector. 
Components have decreasing evaluation priority: first X, then Y.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2f_op_GreaterThanOrEqual">GreaterThanOrEqual</a></td><td>
Determines whether the first specified vector comes after (has superior sorting value than) the second vector, or it is equal to it. 
Components have decreasing evaluation priority: first X, then Y.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2f_op_Inequality">Inequality</a></td><td>
Determines whether two vectors have different values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2f_op_LessThan">LessThan</a></td><td>
Determines whether the first specified vector comes before (has inferior sorting value than) the second vector. 
Components have decreasing evaluation priority: first X, then Y.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2f_op_LessThanOrEqual">LessThanOrEqual</a></td><td>
Determines whether the first specified vector comes before (has inferior sorting value than) the second vector, or it is equal to it. 
Components have decreasing evaluation priority: first X, then Y.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Vector2f_op_Multiply">Multiply</a></td><td>
Multiplies two Vector2f together, returning the dot (internal) product of the two.</td></tr></table>&nbsp;
<a href="#vector2f-structure">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />