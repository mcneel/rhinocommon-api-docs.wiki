# RhinoView.CaptureToBitmap Method (Size, Boolean, Boolean, Boolean)
 

Captures a part of the view contents to a bitmap allowing for visibility of grid and axes.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Bitmap CaptureToBitmap(
	Size size,
	bool grid,
	bool worldAxes,
	bool cplaneAxes
)
```

**VB**<br />
``` VB
Public Function CaptureToBitmap ( 
	size As Size,
	grid As Boolean,
	worldAxes As Boolean,
	cplaneAxes As Boolean
) As Bitmap
```


#### Parameters
&nbsp;<dl><dt>size</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bfwt6fe5" target="_blank">System.Drawing.Size</a><br />The width and height of the returned bitmap.</dd><dt>grid</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the construction plane grid should be visible.</dd><dt>worldAxes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the world axis should be visible.</dd><dt>cplaneAxes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the construction plane close the the grid should be visible.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a><br />A new bitmap.

## See Also


#### Reference
<a href="T_Rhino_Display_RhinoView">RhinoView Class</a><br /><a href="Overload_Rhino_Display_RhinoView_CaptureToBitmap">CaptureToBitmap Overload</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />