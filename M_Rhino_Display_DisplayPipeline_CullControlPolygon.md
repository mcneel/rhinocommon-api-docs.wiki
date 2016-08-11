# DisplayPipeline.CullControlPolygon Method 
 

Returns a value indicating if only points on the side of the surface that face the camera are displayed.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static bool CullControlPolygon()
```

**VB**<br />
``` VB
Public Shared Function CullControlPolygon As Boolean
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if backfaces of surface and mesh control polygons are culled. This value is determined by the _CullControlPolygon command.

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayPipeline">DisplayPipeline Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />