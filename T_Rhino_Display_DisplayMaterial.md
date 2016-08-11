# DisplayMaterial Class
 

\[Missing <summary> documentation for "T:Rhino.Display.DisplayMaterial"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Display.DisplayMaterial<br />
**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class DisplayMaterial : IDisposable
```

**VB**<br />
``` VB
Public Class DisplayMaterial
	Implements IDisposable
```

The DisplayMaterial type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_DisplayMaterial__ctor">DisplayMaterial()</a></td><td>
Constructs a default material.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_DisplayMaterial__ctor_3">DisplayMaterial(Color)</a></td><td>
Constructs a default material with a specific diffuse color.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_DisplayMaterial__ctor_1">DisplayMaterial(DisplayMaterial)</a></td><td>
Duplicate another material.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_DisplayMaterial__ctor_2">DisplayMaterial(Material)</a></td><td>
Initializes a new instance of the DisplayMaterial class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_DisplayMaterial__ctor_4">DisplayMaterial(Color, Double)</a></td><td>
Constructs a default material with a specific diffuse color and transparency.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_DisplayMaterial__ctor_5">DisplayMaterial(Color, Color, Color, Color, Double, Double)</a></td><td>
Constructs a material with custom properties.</td></tr></table>&nbsp;
<a href="#displaymaterial-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayMaterial_Ambient">Ambient</a></td><td>
Gets or sets the Ambient color of the Material. The alpha component of the color will be ignored.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayMaterial_BackAmbient">BackAmbient</a></td><td>
Gets or sets the Ambient color of the back side of the Material. The alpha component of the color will be ignored.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayMaterial_BackDiffuse">BackDiffuse</a></td><td>
Gets or sets the Diffuse color of the back side of the Material. The alpha component of the color will be ignored.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayMaterial_BackEmission">BackEmission</a></td><td>
Gets or sets the Emissive color of the back side of the Material. The alpha component of the color will be ignored.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayMaterial_BackShine">BackShine</a></td><td>
Gets or sets the shine factor of the back side of the material (0.0 to 1.0)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayMaterial_BackSpecular">BackSpecular</a></td><td>
Gets or sets the Specular color of the back side of the Material. The alpha component of the color will be ignored.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayMaterial_BackTransparency">BackTransparency</a></td><td>
Gets or sets the transparency of the back side material (0.0 = opaque to 1.0 = transparent)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayMaterial_Diffuse">Diffuse</a></td><td>
Gets or sets the Diffuse color of the Material. The alpha component of the color will be ignored.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayMaterial_Emission">Emission</a></td><td>
Gets or sets the Emissive color of the Material. The alpha component of the color will be ignored.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayMaterial_IsTwoSided">IsTwoSided</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayMaterial_Shine">Shine</a></td><td>
Gets or sets the shine factor of the material (0.0 to 1.0)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayMaterial_Specular">Specular</a></td><td>
Gets or sets the Specular color of the Material. The alpha component of the color will be ignored.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayMaterial_Transparency">Transparency</a></td><td>
Gets or sets the transparency of the material (0.0 = opaque to 1.0 = transparent)</td></tr></table>&nbsp;
<a href="#displaymaterial-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_DisplayMaterial_Dispose">Dispose()</a></td><td>
Releases all resources used by the DisplayMaterial</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Display_DisplayMaterial_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the DisplayMaterial and optionally releases the managed resources</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Display_DisplayMaterial_Finalize">Finalize</a></td><td> (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_DisplayMaterial_GetBitmapTexture">GetBitmapTexture</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_DisplayMaterial_GetBumpTexture">GetBumpTexture</a></td><td>
Gets the bump texture for this display material.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_DisplayMaterial_GetEnvironmentTexture">GetEnvironmentTexture</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_DisplayMaterial_GetTransparencyTexture">GetTransparencyTexture</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_DisplayMaterial_SetBitmapTexture_1">SetBitmapTexture(String, Boolean)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_DisplayMaterial_SetBitmapTexture">SetBitmapTexture(Texture, Boolean)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_DisplayMaterial_SetBumpTexture_1">SetBumpTexture(String, Boolean)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_DisplayMaterial_SetBumpTexture">SetBumpTexture(Texture, Boolean)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_DisplayMaterial_SetEnvironmentTexture_1">SetEnvironmentTexture(String, Boolean)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_DisplayMaterial_SetEnvironmentTexture">SetEnvironmentTexture(Texture, Boolean)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_DisplayMaterial_SetTransparencyTexture_1">SetTransparencyTexture(String, Boolean)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_DisplayMaterial_SetTransparencyTexture">SetTransparencyTexture(Texture, Boolean)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#displaymaterial-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Display">Rhino.Display Namespace</a><br />