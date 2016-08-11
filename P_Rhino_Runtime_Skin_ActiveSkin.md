# Skin.ActiveSkin Property 
 

Any time Rhino is running there is at most one skin being used (and possibly no skin). If a RhinoCommon based Skin class is being used, use ActiveSkin to get at the instance of this Skin class. May return null if no Skin is being used or if the skin is not a RhinoCommon based skin.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Skin ActiveSkin { get; }
```

**VB**<br />
``` VB
Public Shared ReadOnly Property ActiveSkin As Skin
	Get
```


#### Property Value
Type: <a href="T_Rhino_Runtime_Skin">Skin</a>

## See Also


#### Reference
<a href="T_Rhino_Runtime_Skin">Skin Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />