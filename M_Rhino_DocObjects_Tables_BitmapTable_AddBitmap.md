# BitmapTable.AddBitmap Method 
 

Adds a new bitmap with specified name to the bitmap table.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int AddBitmap(
	string bitmapFilename,
	bool replaceExisting
)
```

**VB**<br />
``` VB
Public Function AddBitmap ( 
	bitmapFilename As String,
	replaceExisting As Boolean
) As Integer
```


#### Parameters
&nbsp;<dl><dt>bitmapFilename</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />If NULL or empty, then a unique name of the form "Bitmap 01" will be automatically created.</dd><dt>replaceExisting</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true and the there is alread a bitmap using the specified name, then that bitmap is replaced. If false and there is already a bitmap using the specified name, then -1 is returned.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />index of new bitmap in table on success. -1 on error.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_BitmapTable">BitmapTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />