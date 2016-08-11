# File3dmObjectTable.Delete Method (IEnumerable(Guid))
 

Deletes a collection of objects from the document.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int Delete(
	IEnumerable<Guid> objectIds
)
```

**VB**<br />
``` VB
Public Function Delete ( 
	objectIds As IEnumerable(Of Guid)
) As Integer
```


#### Parameters
&nbsp;<dl><dt>objectIds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>)<br />Ids of all objects to delete.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The number of successfully deleted objects.

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dmObjectTable">File3dmObjectTable Class</a><br /><a href="Overload_Rhino_FileIO_File3dmObjectTable_Delete">Delete Overload</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />