# ColorCMYK Structure
 

Represents a CMYK (Cyan, Magenta, Yellow, Key) color with double precision floating point channels. CMYK colors are used primarily in printing environments as they provide a good simulation of physical ink.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct ColorCMYK
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure ColorCMYK
```

The ColorCMYK type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_ColorCMYK__ctor_3">ColorCMYK(Color)</a></td><td>
Initializes a new instance of ColorCMYK that is equivalent to an RGB color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_ColorCMYK__ctor">ColorCMYK(Double, Double, Double)</a></td><td>
Initializes a new instance of ColorCMYK with custom channel values. The cyan, magenta and yellow values will be adjusted based on their combined darkness.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_ColorCMYK__ctor_1">ColorCMYK(Double, Double, Double, Double)</a></td><td>
Initializes a new instance of ColorCMYK with custom channel values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_ColorCMYK__ctor_2">ColorCMYK(Double, Double, Double, Double, Double)</a></td><td>
Initializes a new instance of ColorCMYK with custom channel values.</td></tr></table>&nbsp;
<a href="#colorcmyk-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_ColorCMYK_A">A</a></td><td>
Gets or sets the Alpha channel value. Alpha channels are limited to the 0~1 range.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_ColorCMYK_C">C</a></td><td>
Gets or sets the Cyan channel value. Cyan channels are limited to the 0~1 range.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_ColorCMYK_K">K</a></td><td>
Gets or sets the Key channel value. Key channels are limited to the 0~1 range.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_ColorCMYK_M">M</a></td><td>
Gets or sets the Magenta channel value. Magenta channels are limited to the 0~1 range.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_ColorCMYK_Y">Y</a></td><td>
Gets or sets the Yellow channel value. Yellow channels are limited to the 0~1 range.</td></tr></table>&nbsp;
<a href="#colorcmyk-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorCMYK_CreateFromHSL">CreateFromHSL</a></td><td>
Constructs the nearest CMYK equivalent of an HSL color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorCMYK_CreateFromLAB">CreateFromLAB</a></td><td>
Constructs the nearest CMYK equivalent of a LAB color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorCMYK_CreateFromLCH">CreateFromLCH</a></td><td>
Constructs the nearest CMYK equivalent of a LCH color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorCMYK_CreateFromXYZ">CreateFromXYZ</a></td><td>
Constructs the nearest CMYK equivalent of an XYZ color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">Equals</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr></table>&nbsp;
<a href="#colorcmyk-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorCMYK_op_Implicit">Implicit(ColorCMYK to Color)</a></td><td>
Implicitly converts a CMYK color into a .Net library color.</td></tr></table>&nbsp;
<a href="#colorcmyk-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Display">Rhino.Display Namespace</a><br />