# Interval Methods
 

The <a href="T_Rhino_Geometry_Interval">Interval</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_CompareTo">CompareTo</a></td><td>
Compares this <a href="T_Rhino_Geometry_Interval">Interval</a> with another interval. 
The lower bound has first evaluation priority.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_EpsilonEquals">EpsilonEquals</a></td><td>
Check that all values in other are within epsilon of the values in this</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current <a href="T_Rhino_Geometry_Interval">Interval</a>, comparing by value.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_Equals">Equals(Interval)</a></td><td>
Determines whether the specified <a href="T_Rhino_Geometry_Interval">Interval</a> is equal to the current <a href="T_Rhino_Geometry_Interval">Interval</a>, comparing by value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Interval_FromIntersection">FromIntersection</a></td><td>
Returns a new Interval that is the Intersection of the two input Intervals.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Interval_FromUnion">FromUnion</a></td><td>
Returns a new Interval which contains both inputs.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_GetHashCode">GetHashCode</a></td><td>
Computes the hash code for this <a href="T_Rhino_Geometry_Interval">Interval</a> object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_Grow">Grow</a></td><td>
Grows the <a href="T_Rhino_Geometry_Interval">Interval</a> to include the given number.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_IncludesInterval">IncludesInterval(Interval)</a></td><td>
Tests another interval for Interval inclusion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_IncludesInterval_1">IncludesInterval(Interval, Boolean)</a></td><td>
Tests another interval for Interval inclusion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_IncludesParameter">IncludesParameter(Double)</a></td><td>
Tests a parameter for Interval inclusion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_IncludesParameter_1">IncludesParameter(Double, Boolean)</a></td><td>
Tests a parameter for Interval inclusion.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_MakeIncreasing">MakeIncreasing</a></td><td>
Ensures this <a href="T_Rhino_Geometry_Interval">Interval</a> is either singleton or increasing.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_NormalizedIntervalAt">NormalizedIntervalAt</a></td><td>
Converts interval value, or pair of values, to normalized parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_NormalizedParameterAt">NormalizedParameterAt</a></td><td>
Converts interval value, or pair of values, to normalized parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_ParameterAt">ParameterAt</a></td><td>
Converts normalized parameter to interval value, or pair of values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_ParameterIntervalAt">ParameterIntervalAt</a></td><td>
Converts normalized parameter to interval value, or pair of values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_Reverse">Reverse</a></td><td>
Changes interval to [-T1, -T0].</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_Swap">Swap</a></td><td>
Exchanges T0 and T1.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Interval_ToString">ToString</a></td><td>
Returns a string representation of this <a href="T_Rhino_Geometry_Interval">Interval</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#interval-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Interval">Interval Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />