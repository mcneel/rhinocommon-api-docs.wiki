# RhinoViewport.Magnify Method (Double, Boolean, Point)
 

Zooms or dollies in order to scale the viewport projection of observed objects.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Magnify(
	double magnificationFactor,
	bool mode,
	Point fixedScreenPoint
)
```

**VB**<br />
``` VB
Public Function Magnify ( 
	magnificationFactor As Double,
	mode As Boolean,
	fixedScreenPoint As Point
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>magnificationFactor</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The scale factor.</dd><dt>mode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />false = perform a "dolly" magnification by moving the camera towards/away from the target so that the amount of the screen subtended by an object changes. true = perform a "zoom" magnification by adjusting the "lens" angle</dd><dt>fixedScreenPoint</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bk9hwzbw" target="_blank">System.Drawing.Point</a><br />A point in the sceen that should remain fixed.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if operation succeeded; otherwise false.

## See Also


#### Reference
<a href="T_Rhino_Display_RhinoViewport">RhinoViewport Class</a><br /><a href="Overload_Rhino_Display_RhinoViewport_Magnify">Magnify Overload</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />