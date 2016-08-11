# ObjectPlotColorSource Enumeration
 

Defines enumerated values for the source of plotting/printing color of single objects.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public enum ObjectPlotColorSource
```

**VB**<br />
``` VB
Public Enumeration ObjectPlotColorSource
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectPlotColorSource.PlotColorFromLayer">**PlotColorFromLayer**</td><td>0</td><td>use plot color assigned to layer.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectPlotColorSource.PlotColorFromObject">**PlotColorFromObject**</td><td>1</td><td>use plot color assigned to object.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectPlotColorSource.PlotColorFromDisplay">**PlotColorFromDisplay**</td><td>2</td><td>use display color.</td></tr><tr><td /><td target="F:Rhino.DocObjects.ObjectPlotColorSource.PlotColorFromParent">**PlotColorFromParent**</td><td>3</td><td>for objects with parents (like objects in instance references, use parent plot color) if no parent, treat as plot_color_from_layer.</td></tr></table>

## See Also


#### Reference
<a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />