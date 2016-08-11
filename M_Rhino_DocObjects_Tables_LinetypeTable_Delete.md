# LinetypeTable.Delete Method (IEnumerable(Int32), Boolean)
 

Deletes multiple linetypes.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Delete(
	IEnumerable<int> indices,
	bool quiet
)
```

**VB**<br />
``` VB
Public Function Delete ( 
	indices As IEnumerable(Of Integer),
	quiet As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>indices</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />An array, a list or any enumerable instance of linetype indices.</dd><dt>quiet</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, no warning message box appears if a linetype the linetype cannot be deleted because it is the current linetype or it contains active geometry.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if operation succeeded.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_LinetypeTable">LinetypeTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_LinetypeTable_Delete">Delete Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />