# Texture.GetAlphaBlendValues Method 
 

If the TextureCombineMode is Blend, then the blending function for alpha is determined by 
new alpha = constant + a0*(current alpha) + a1*(texture alpha) + a2*min(current alpha,texture alpha) + a3*max(current alpha,texture alpha)


**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void GetAlphaBlendValues(
	out double constant,
	out double a0,
	out double a1,
	out double a2,
	out double a3
)
```

**VB**<br />
``` VB
Public Sub GetAlphaBlendValues ( 
	<OutAttribute> ByRef constant As Double,
	<OutAttribute> ByRef a0 As Double,
	<OutAttribute> ByRef a1 As Double,
	<OutAttribute> ByRef a2 As Double,
	<OutAttribute> ByRef a3 As Double
)
```


#### Parameters
&nbsp;<dl><dt>constant</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />\[Missing <param name="constant"/> documentation for "M:Rhino.DocObjects.Texture.GetAlphaBlendValues(System.Double@,System.Double@,System.Double@,System.Double@,System.Double@)"\]</dd><dt>a0</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />\[Missing <param name="a0"/> documentation for "M:Rhino.DocObjects.Texture.GetAlphaBlendValues(System.Double@,System.Double@,System.Double@,System.Double@,System.Double@)"\]</dd><dt>a1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />\[Missing <param name="a1"/> documentation for "M:Rhino.DocObjects.Texture.GetAlphaBlendValues(System.Double@,System.Double@,System.Double@,System.Double@,System.Double@)"\]</dd><dt>a2</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />\[Missing <param name="a2"/> documentation for "M:Rhino.DocObjects.Texture.GetAlphaBlendValues(System.Double@,System.Double@,System.Double@,System.Double@,System.Double@)"\]</dd><dt>a3</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />\[Missing <param name="a3"/> documentation for "M:Rhino.DocObjects.Texture.GetAlphaBlendValues(System.Double@,System.Double@,System.Double@,System.Double@,System.Double@)"\]</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Texture">Texture Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />