# DisplayPipeline.InterruptDrawing Method 
 

Tests to see if the pipeline should stop drawing more geometry and just show what it has so far. If a drawing operation is taking a long time, this function will return true and tell Rhino it should just finish up and show the frame buffer. This is used in dynamic drawing operations.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool InterruptDrawing()
```

**VB**<br />
``` VB
Public Function InterruptDrawing As Boolean
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the pipeline should stop attempting to draw more geometry and just show the frame buffer.

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayPipeline">DisplayPipeline Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />