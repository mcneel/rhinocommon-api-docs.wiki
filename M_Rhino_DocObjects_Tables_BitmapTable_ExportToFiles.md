# BitmapTable.ExportToFiles Method 
 

Exports all the bitmaps in the table to files.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int ExportToFiles(
	string directoryPath,
	int overwrite
)
```

**VB**<br />
``` VB
Public Function ExportToFiles ( 
	directoryPath As String,
	overwrite As Integer
) As Integer
```


#### Parameters
&nbsp;<dl><dt>directoryPath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />full path to the directory where the bitmaps should be saved. If NULL, a dialog is used to interactively get the directory name.</dd><dt>overwrite</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />0 = no, 1 = yes, 2 = ask.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Number of bitmaps written.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_BitmapTable">BitmapTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />