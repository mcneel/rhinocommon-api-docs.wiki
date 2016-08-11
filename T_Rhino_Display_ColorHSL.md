# ColorHSL Structure
 

Represents an HSL (Hue, Saturation, Luminance) color with double precision floating point channels. HSL colors are used primarily in Graphical User Interface environments as they provide a very natural approach to picking colors.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct ColorHSL
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure ColorHSL
```

The ColorHSL type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_ColorHSL__ctor_2">ColorHSL(Color)</a></td><td>
Constructs a new instance of ColorHSL that is equivalent to an RGB color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_ColorHSL__ctor">ColorHSL(Double, Double, Double)</a></td><td>
Constructs a new instance of ColorHSL with custom channel values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_ColorHSL__ctor_1">ColorHSL(Double, Double, Double, Double)</a></td><td>
Constructs a new instance of ColorHSL with custom channel values.</td></tr></table>&nbsp;
<a href="#colorhsl-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_ColorHSL_A">A</a></td><td>
Gets or sets the alpha channel value. Alpha channels are limited to a 0~1 range.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_ColorHSL_H">H</a></td><td>
Gets or sets the hue channel value. Hue channels rotate between 0.0 and 1.0.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_ColorHSL_L">L</a></td><td>
Gets or sets the luminance channel value. Luminance channels are limited to a 0~1 range.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_ColorHSL_S">S</a></td><td>
Gets or sets the saturation channel value. Saturation channels are limited to a 0~1 range.</td></tr></table>&nbsp;
<a href="#colorhsl-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorHSL_CreateFromCMYK">CreateFromCMYK</a></td><td>
Create the nearest HSL equivalent of a CMYK color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorHSL_CreateFromLAB">CreateFromLAB</a></td><td>
Create the nearest HSL equivalent of a LAB color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorHSL_CreateFromLCH">CreateFromLCH</a></td><td>
Create the nearest HSL equivalent of a LCH color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorHSL_CreateFromXYZ">CreateFromXYZ</a></td><td>
Create the nearest HSL equivalent of an XYZ color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">Equals</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_ColorHSL_ToArgbColor">ToArgbColor</a></td><td>
Convert HSL color to an equivalent System.Drawing.Color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr></table>&nbsp;
<a href="#colorhsl-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorHSL_op_Implicit">Implicit(ColorHSL to Color)</a></td><td>
Implicitly converts a ColorHSL in a .Net library color.</td></tr></table>&nbsp;
<a href="#colorhsl-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Display">Rhino.Display Namespace</a><br />