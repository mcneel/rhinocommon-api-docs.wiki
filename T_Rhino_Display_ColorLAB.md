# ColorLAB Structure
 

Represents a LAB (Lightness, A, B) color with double precision floating point channels. LAB colors are based on nonlinearly compressed CIE XYZ color space coordinates. The A and B parameters of a LAB color represent the opponents.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct ColorLAB
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure ColorLAB
```

The ColorLAB type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_ColorLAB__ctor_2">ColorLAB(Color)</a></td><td>
Constructs a new instance of ColorLAB that is equivalent to an RGB color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_ColorLAB__ctor">ColorLAB(Double, Double, Double)</a></td><td>
Constructs a new instance of ColorLAB with custom channel values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_ColorLAB__ctor_1">ColorLAB(Double, Double, Double, Double)</a></td><td>
Constructs a new instance of ColorLAB with custom channel values.</td></tr></table>&nbsp;
<a href="#colorlab-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_ColorLAB_A">A</a></td><td>
Gets or sets the Base channel. The channel is limited to 0~1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_ColorLAB_Alpha">Alpha</a></td><td>
Gets or sets the Alpha channel. The channel is limited to 0~1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_ColorLAB_B">B</a></td><td>
Gets or sets the Opponent channel. The channel is limited to 0~1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_ColorLAB_L">L</a></td><td>
Gets or sets the lightness channel. The channel is limited to 0~1.</td></tr></table>&nbsp;
<a href="#colorlab-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorLAB_CreateFromCMYK">CreateFromCMYK</a></td><td>
Create the nearest LAB equivalent of a CMYK color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorLAB_CreateFromHSL">CreateFromHSL</a></td><td>
Create the nearest LAB equivalent of an HSL color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorLAB_CreateFromLCH">CreateFromLCH</a></td><td>
Create the nearest LAB equivalent of an LCH color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorLAB_CreateFromXYZ">CreateFromXYZ</a></td><td>
Create the nearest LAB equivalent of an XYZ color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">Equals</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr></table>&nbsp;
<a href="#colorlab-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorLAB_op_Implicit">Implicit(ColorLAB to Color)</a></td><td>
Implicitly converts a LAB color into a .Net library color.</td></tr></table>&nbsp;
<a href="#colorlab-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Display">Rhino.Display Namespace</a><br />