# VisualAnalysisMode.DrawPointCloudObject Method 
 

Draws one point cloud. Override this method to add your custom behavior. 
The default implementation does nothing.


**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual void DrawPointCloudObject(
	PointCloudObject pointCloud,
	DisplayPipeline pipeline
)
```

**VB**<br />
``` VB
Protected Overridable Sub DrawPointCloudObject ( 
	pointCloud As PointCloudObject,
	pipeline As DisplayPipeline
)
```


#### Parameters
&nbsp;<dl><dt>pointCloud</dt><dd>Type: <a href="T_Rhino_DocObjects_PointCloudObject">Rhino.DocObjects.PointCloudObject</a><br />A point cloud object.</dd><dt>pipeline</dt><dd>Type: <a href="T_Rhino_Display_DisplayPipeline">Rhino.Display.DisplayPipeline</a><br />The current display pipeline.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Display_VisualAnalysisMode">VisualAnalysisMode Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />