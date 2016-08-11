# DisplayPipeline.Measure2dText Method 
 

Determines screen rectangle that would be drawn to using the Draw2dText(..) function with the same parameters.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Rectangle Measure2dText(
	string text,
	Point2d definitionPoint,
	bool middleJustified,
	double rotationRadians,
	int height,
	string fontFace
)
```

**VB**<br />
``` VB
Public Function Measure2dText ( 
	text As String,
	definitionPoint As Point2d,
	middleJustified As Boolean,
	rotationRadians As Double,
	height As Integer,
	fontFace As String
) As Rectangle
```


#### Parameters
&nbsp;<dl><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />text to measure.</dd><dt>definitionPoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point2d">Rhino.Geometry.Point2d</a><br />either lower-left or middle of text.</dd><dt>middleJustified</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true=middle justified. false=lower-left justified.</dd><dt>rotationRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />text rotation in radians</dd><dt>height</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />height in pixels (good default is 12)</dd><dt>fontFace</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />font name (good default is "Arial")</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a><br />rectangle in the viewport's screen coordinates on success.

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayPipeline">DisplayPipeline Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />