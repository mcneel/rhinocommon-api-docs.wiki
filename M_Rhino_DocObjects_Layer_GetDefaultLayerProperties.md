# Layer.GetDefaultLayerProperties Method 
 

Constructs a layer with the current default properties. The default layer properties are: 
color = Rhino.ApplicationSettings.AppearanceSettings.DefaultLayerColor

line style = Rhino.ApplicationSettings.AppearanceSettings.DefaultLayerLineStyle

material index = -1

iges level = -1

mode = NormalLayer

name = empty

layer index = 0 (ignored by AddLayer)


**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Layer GetDefaultLayerProperties()
```

**VB**<br />
``` VB
Public Shared Function GetDefaultLayerProperties As Layer
```


#### Return Value
Type: <a href="T_Rhino_DocObjects_Layer">Layer</a><br />A new layer instance.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Layer">Layer Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />