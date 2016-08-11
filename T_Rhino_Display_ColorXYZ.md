# ColorXYZ Structure
 

Represents an XYZ (Hue, Saturation, Luminance) color with double precision floating point channels. XYZ colors are based on the CIE 1931 XYZ color space standard and they mimic the natural sensitivity of cones in the human retina.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct ColorXYZ
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure ColorXYZ
```

The ColorXYZ type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_ColorXYZ__ctor_2">ColorXYZ(Color)</a></td><td>
Constructs a new instance of ColorXYZ that is equivalent to an RGB color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_ColorXYZ__ctor">ColorXYZ(Double, Double, Double)</a></td><td>
Constructs a new instance of ColorXYZ with custom channel values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_ColorXYZ__ctor_1">ColorXYZ(Double, Double, Double, Double)</a></td><td>
Constructs a new instance of ColorXYZ with custom channel values.</td></tr></table>&nbsp;
<a href="#colorxyz-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_ColorXYZ_A">A</a></td><td>
Gets or set the Alpha channel value. Channel will be limited to 0~1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_ColorXYZ_X">X</a></td><td>
Gets or set the X channel value. Channel will be limited to 0~1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_ColorXYZ_Y">Y</a></td><td>
Gets or set the Y channel value. Channel will be limited to 0~1.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_ColorXYZ_Z">Z</a></td><td>
Gets or set the Z channel value. Channel will be limited to 0~1.</td></tr></table>&nbsp;
<a href="#colorxyz-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorXYZ_CreateFromCMYK">CreateFromCMYK</a></td><td>
Create the nearest XYZ equivalent of a CMYK color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorXYZ_CreateFromHSL">CreateFromHSL</a></td><td>
Create the nearest XYZ equivalent of an HSL color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorXYZ_CreateFromLAB">CreateFromLAB</a></td><td>
Create the nearest XYZ equivalent of a Lab color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorXYZ_CreateFromLCH">CreateFromLCH</a></td><td>
Create the nearest XYZ equivalent of an LCH color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">Equals</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr></table>&nbsp;
<a href="#colorxyz-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_ColorXYZ_op_Implicit">Implicit(ColorXYZ to Color)</a></td><td>
Implicitly converts a XYZ color into a .Net library color.</td></tr></table>&nbsp;
<a href="#colorxyz-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Display">Rhino.Display Namespace</a><br />