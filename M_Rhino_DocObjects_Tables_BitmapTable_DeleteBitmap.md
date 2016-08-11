# BitmapTable.DeleteBitmap Method 
 

Deletes a bitmap.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool DeleteBitmap(
	string bitmapFilename
)
```

**VB**<br />
``` VB
Public Function DeleteBitmap ( 
	bitmapFilename As String
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>bitmapFilename</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The bitmap file name.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if successful. false if the bitmap cannot be deleted because it is the current bitmap or because it bitmap contains active geometry.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_BitmapTable">BitmapTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />