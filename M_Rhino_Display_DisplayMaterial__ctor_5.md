# DisplayMaterial Constructor (Color, Color, Color, Color, Double, Double)
 

Constructs a material with custom properties.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public DisplayMaterial(
	Color diffuse,
	Color specular,
	Color ambient,
	Color emission,
	double shine,
	double transparency
)
```

**VB**<br />
``` VB
Public Sub New ( 
	diffuse As Color,
	specular As Color,
	ambient As Color,
	emission As Color,
	shine As Double,
	transparency As Double
)
```


#### Parameters
&nbsp;<dl><dt>diffuse</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />Diffuse color of material. The alpha component of the Diffuse color is ignored.</dd><dt>specular</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />Specular color of material. The alpha component of the Specular color is ignored.</dd><dt>ambient</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />Ambient color of material. The alpha component of the Ambient color is ignored.</dd><dt>emission</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/14w97wkc" target="_blank">System.Drawing.Color</a><br />Emission color of material. The alpha component of the Emission color is ignored.</dd><dt>shine</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Shine (highlight size) of material.</dd><dt>transparency</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Transparency of material (0.0 = opaque, 1.0 = transparent)</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayMaterial">DisplayMaterial Class</a><br /><a href="Overload_Rhino_Display_DisplayMaterial__ctor">DisplayMaterial Overload</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />