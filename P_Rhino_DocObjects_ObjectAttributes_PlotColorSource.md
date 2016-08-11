# ObjectAttributes.PlotColorSource Property 
 

The color used to plot an object on paper is specified in one of three ways. If PlotColorSource is ON::plot_color_from_layer, then the object's layer ON_Layer::PlotColor() is used. If PlotColorSource is ON::plot_color_from_object, then value of PlotColor() is used.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public ObjectPlotColorSource PlotColorSource { get; set; }
```

**VB**<br />
``` VB
Public Property PlotColorSource As ObjectPlotColorSource
	Get
	Set
```


#### Property Value
Type: <a href="T_Rhino_DocObjects_ObjectPlotColorSource">ObjectPlotColorSource</a>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ObjectAttributes">ObjectAttributes Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />