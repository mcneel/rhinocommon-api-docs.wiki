# TextureCombineMode Enumeration
 

Determines how this texture is combined with others in a material's texture list.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public enum TextureCombineMode
```

**VB**<br />
``` VB
Public Enumeration TextureCombineMode
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.DocObjects.TextureCombineMode.None">**None**</td><td>0</td><td /></tr><tr><td /><td target="F:Rhino.DocObjects.TextureCombineMode.Modulate">**Modulate**</td><td>1</td><td>Modulate with material diffuse color</td></tr><tr><td /><td target="F:Rhino.DocObjects.TextureCombineMode.Decal">**Decal**</td><td>2</td><td>Decal</td></tr><tr><td /><td target="F:Rhino.DocObjects.TextureCombineMode.Blend">**Blend**</td><td>3</td><td>Blend texture with others in the material To "add" a texture, set BlendAmount = +1 To "subtract" a texture, set BlendAmount = -1</td></tr></table>

## See Also


#### Reference
<a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />