# RhinoDoc.ExtractPreviewImage Method 
 

Extracts the bitmap preview image from the specified model (3DM).

**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Bitmap ExtractPreviewImage(
	string path
)
```

**VB**<br />
``` VB
Public Shared Function ExtractPreviewImage ( 
	path As String
) As Bitmap
```


#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The model (3DM) from which to extract the preview image. If null, the currently loaded model is used.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a><br />true on success.

## See Also


#### Reference
<a href="T_Rhino_RhinoDoc">RhinoDoc Class</a><br /><a href="N_Rhino">Rhino Namespace</a><br />