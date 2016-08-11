# Interval Structure
 

Represents an interval in one-dimensional space, that is defined as two extrema or bounds.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct Interval : ISerializable, IEquatable<Interval>, 
	IComparable<Interval>, IComparable, IEpsilonComparable<Interval>
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure Interval
	Implements ISerializable, IEquatable(Of Interval), 
	IComparable(Of Interval), IComparable, IEpsilonComparable(Of Interval)
```

The Interval type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval__ctor">Interval(Interval)</a></td><td>
Initializes a new instance copying the other instance values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval__ctor_1">Interval(Double, Double)</a></td><td>
Initializes a new instance of the Rhino.Geometry.Interval class.</td></tr></table>&nbsp;
<a href="#interval-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Interval_IsDecreasing">IsDecreasing</a></td><td>
Returns true if T[0] > T[1].</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Interval_IsIncreasing">IsIncreasing</a></td><td>
Returns true if T0 < T1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Interval_IsSingleton">IsSingleton</a></td><td>
Returns true if T0 == T1 != ON.UnsetValue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Interval_IsValid">IsValid</a></td><td>
Gets a value indicating whether or not this Interval is valid. Valid intervals must contain valid numbers.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Interval_Item">Item</a></td><td>
Gets or sets the indexed bound of this Interval.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Interval_Length">Length</a></td><td>
Gets the signed length of the numeric range. If the interval is decreasing, a negative length will be returned.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Interval_Max">Max</a></td><td>
Gets the larger of T0 and T1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Geometry_Interval_Mid">Mid</a></td><td>
Gets the average of T0 and T1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Interval_Min">Min</a></td><td>
Gets the smaller of T0 and T1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Interval_T0">T0</a></td><td>
Gets or sets the lower bound of the Interval.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Interval_T1">T1</a></td><td>
Gets or sets the upper bound of the Interval.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Geometry_Interval_Unset">Unset</a></td><td>
Gets an Interval whose limits are RhinoMath.UnsetValue.</td></tr></table>&nbsp;
<a href="#interval-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_CompareTo">CompareTo</a></td><td>
Compares this Interval with another interval. 
The lower bound has first evaluation priority.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current Interval, comparing by value.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_Equals">Equals(Interval)</a></td><td>
Determines whether the specified Interval is equal to the current Interval, comparing by value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Interval_FromIntersection">FromIntersection</a></td><td>
Returns a new Interval that is the Intersection of the two input Intervals.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Interval_FromUnion">FromUnion</a></td><td>
Returns a new Interval which contains both inputs.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_GetHashCode">GetHashCode</a></td><td>
Computes the hash code for this Interval object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_Grow">Grow</a></td><td>
Grows the Interval to include the given number.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_IncludesInterval">IncludesInterval(Interval)</a></td><td>
Tests another interval for Interval inclusion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_IncludesInterval_1">IncludesInterval(Interval, Boolean)</a></td><td>
Tests another interval for Interval inclusion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_IncludesParameter">IncludesParameter(Double)</a></td><td>
Tests a parameter for Interval inclusion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_IncludesParameter_1">IncludesParameter(Double, Boolean)</a></td><td>
Tests a parameter for Interval inclusion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_MakeIncreasing">MakeIncreasing</a></td><td>
Ensures this Interval is either singleton or increasing.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_NormalizedIntervalAt">NormalizedIntervalAt</a></td><td>
Converts interval value, or pair of values, to normalized parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_NormalizedParameterAt">NormalizedParameterAt</a></td><td>
Converts interval value, or pair of values, to normalized parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_ParameterAt">ParameterAt</a></td><td>
Converts normalized parameter to interval value, or pair of values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_ParameterIntervalAt">ParameterIntervalAt</a></td><td>
Converts normalized parameter to interval value, or pair of values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_Reverse">Reverse</a></td><td>
Changes interval to [-T1, -T0].</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_Swap">Swap</a></td><td>
Exchanges T0 and T1.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_ToString">ToString</a></td><td>
Returns a string representation of this Interval.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#interval-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Interval_op_Addition_1">Addition(Double, Interval)</a></td><td>
Shifts an interval by a specific amount (addition).</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Interval_op_Addition">Addition(Interval, Double)</a></td><td>
Shifts a Interval by a specific amount (addition).</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Interval_op_Equality">Equality</a></td><td>
Determines whether the two Intervals have equal values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Interval_op_GreaterThan">GreaterThan</a></td><td>
Determines whether the first specified Interval comes after (has superior sorting value than) the second Interval. 
The lower bound has first evaluation priority.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Interval_op_GreaterThanOrEqual">GreaterThanOrEqual</a></td><td>
Determines whether the first specified Interval comes after (has superior sorting value than) the second Interval, or is equal to it. 
The lower bound has first evaluation priority.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Interval_op_Inequality">Inequality</a></td><td>
Determines whether the two Intervals have different values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Interval_op_LessThan">LessThan</a></td><td>
Determines whether the first specified Interval comes before (has inferior sorting value than) the second Interval. 
The lower bound has first evaluation priority.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Interval_op_LessThanOrEqual">LessThanOrEqual</a></td><td>
Determines whether the first specified Interval comes before (has inferior sorting value than) the second Interval, or is equal to it. 
The lower bound has first evaluation priority.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Interval_op_Subtraction_1">Subtraction(Double, Interval)</a></td><td>
Shifts an interval by a specific amount (subtraction).</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Interval_op_Subtraction">Subtraction(Interval, Double)</a></td><td>
Shifts an interval by a specific amount (subtraction).</td></tr></table>&nbsp;
<a href="#interval-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />