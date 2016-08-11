# ColorLCH Structure
 

Represents an LCH (Lightness, A, B) color with double precision floating point channels. LCH colors (also sometimes called CIELUV) are transformation of the 1931 CIE XYZ color space, in order to approach perceptual uniformity. They are primarily used in computer graphics which deal with colored lights.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct ColorLCH
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure ColorLCH
```

The ColorLCH type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_ColorLCH__ctor_2">ColorLCH(Color)</a></td><td>
Constructs a new instance of ColorLCH that is equivalent to an RGB color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_ColorLCH__ctor">ColorLCH(Double, Double, Double)</a></td><td>
Constructs a new instance of ColorLCH with custom channel values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_ColorLCH__ctor_1">ColorLCH(Double, Double, Double, Double)</a></td><td>
Constructs a new instance of ColorLCH with custom channel values.</td></tr></table>&nbsp;
<a href="#colorlch-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_ColorLCH_A">A</a></td><td>
Gets or sets the Alpha channel. The Alpha channel is limited to the 0~1 range.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_ColorLCH_C">C</a></td><td>
Gets or sets the Chroma channel. Chroma is defined from -1.0 to +1.0.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_ColorLCH_H">H</a></td><td>
Gets or sets the Hue channel. The hue channel is limited to the 0~360 degree range.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_ColorLCH_L">L</a></td><td>
Gets or sets the Lightness channel.</td></tr></table>&nbsp;
<a href="#colorlch-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorLCH_CreateFromCMYK">CreateFromCMYK</a></td><td>
Create the nearest LCH equivalent of a CMYK color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorLCH_CreateFromHSL">CreateFromHSL</a></td><td>
Create the nearest LCH equivalent of an HSL color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorLCH_CreateFromLAB">CreateFromLAB</a></td><td>
Create the nearest LCH equivalent of a LAB color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorLCH_CreateFromXYZ">CreateFromXYZ</a></td><td>
Create the nearest LCH equivalent of an XYZ color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">Equals</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_ColorLCH_MakePositive">MakePositive</a></td><td>
Ensure the Chromaticity of this color is positive.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr></table>&nbsp;
<a href="#colorlch-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorLCH_op_Implicit">Implicit(ColorLCH to Color)</a></td><td>
Implicitly converts a LCH color into a .Net library color.</td></tr></table>&nbsp;
<a href="#colorlch-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Display">Rhino.Display Namespace</a><br />