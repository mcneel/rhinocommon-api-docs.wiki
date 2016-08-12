# RhinoMath Class
 

Provides constants and static methods that are additional to <a href="http://msdn2.microsoft.com/en-us/library/4zfefwz9" target="_blank">Math</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.RhinoMath<br />
**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static class RhinoMath
```

**VB**<br />
``` VB
Public NotInheritable Class RhinoMath
```

The RhinoMath type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoMath_Clamp">Clamp(Double, Double, Double)</a></td><td>
Restricts a <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> to be specified within an interval of two numbers.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoMath_Clamp_1">Clamp(Int32, Int32, Int32)</a></td><td>
Restricts a <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> to be specified within an interval of two integers.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoMath_CRC32">CRC32(UInt32, Byte[])</a></td><td>
Advances the cyclic redundancy check value remainder given a byte array. http://en.wikipedia.org/wiki/Cyclic_redundancy_check.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_RhinoMath_CRC32_1">CRC32(UInt32, Double)</a></td><td>
Advances the cyclic redundancy check value remainder given a <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>. http://en.wikipedia.org/wiki/Cyclic_redundancy_check.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoMath_CRC32_2">CRC32(UInt32, Int32)</a></td><td>
Advances the cyclic redundancy check value remainder given a <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>. http://en.wikipedia.org/wiki/Cyclic_redundancy_check.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoMath_EpsilonEquals">EpsilonEquals(Double, Double, Double)</a></td><td>
Compare two doubles for equality within some "epsilon" range</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoMath_EpsilonEquals_1">EpsilonEquals(Single, Single, Single)</a></td><td>
Compare to floats for equality within some "epsilon" range</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoMath_IsValidDouble">IsValidDouble</a></td><td>
Determines whether a <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> value is valid within the RhinoCommon context. 
Rhino does not use Double.NaN by convention, so this test evaluates to true if:

x is not equal to RhinoMath.UnsetValue

System.Double.IsNaN(x) evaluates to false

System.Double.IsInfinity(x) evaluates to false</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoMath_IsValidSingle">IsValidSingle</a></td><td>
Determines whether a <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a> value is valid within the RhinoCommon context. 
Rhino does not use Single.NaN by convention, so this test evaluates to true if:

x is not equal to RhinoMath.UnsetValue,

System.Single.IsNaN(x) evaluates to false

System.Single.IsInfinity(x) evaluates to false</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoMath_ToDegrees">ToDegrees</a></td><td>
Convert an angle from radians to degrees.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoMath_ToRadians">ToRadians</a></td><td>
Convert an angle from degrees to radians.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_RhinoMath_UnitScale">UnitScale</a></td><td>
Computes the scale factor for changing the measurements unit systems.</td></tr></table>&nbsp;
<a href="#rhinomath-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Rhino_RhinoMath_DefaultAngleTolerance">DefaultAngleTolerance</a></td><td>
Represents the default angle tolerance, used when no other values are provided. 
This is one degree, expressed in radians.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Rhino_RhinoMath_SqrtEpsilon">SqrtEpsilon</a></td><td>
Represents a default value that is used when comparing square roots. 
This value is several orders of magnitude larger than <a href="F_Rhino_RhinoMath_ZeroTolerance">ZeroTolerance</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Rhino_RhinoMath_UnsetSingle">UnsetSingle</a></td><td>
Gets the single precision floating point number that is considered 'unset' in Rhino.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Rhino_RhinoMath_UnsetValue">UnsetValue</a></td><td>
Gets the Rhino standard Unset value. Use this value rather than Double.NaN when a bogus floating point value is required.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_Rhino_RhinoMath_ZeroTolerance">ZeroTolerance</a></td><td>
Gets the Zero Tolerance constant (1.0e-12).</td></tr></table>&nbsp;
<a href="#rhinomath-class">Back to Top</a>

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino">Rhino Namespace</a><br />