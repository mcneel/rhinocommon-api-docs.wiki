# ObjectPlotWeightSource Enumeration
 

Defines enumerated values for the source of plotting/printing weight of single objects.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public enum ObjectPlotWeightSource
```

**VB**<br />
``` VB
Public Enumeration ObjectPlotWeightSource
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectPlotWeightSource.PlotWeightFromLayer">**PlotWeightFromLayer**</td><td>0</td><td>use plot color assigned to layer.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectPlotWeightSource.PlotWeightFromObject">**PlotWeightFromObject**</td><td>1</td><td>use plot color assigned to object.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectPlotWeightSource.PlotWeightFromParent">**PlotWeightFromParent**</td><td>3</td><td>for objects with parents (like objects in instance references, use parent plot color) if no parent, treat as plot_color_from_layer.</td></tr></table>

## See Also


#### Reference
<a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />