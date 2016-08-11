# ObjectTable.Purge Method (UInt32)
 

Removes object from document and deletes the pointer. Typically you will want to call Delete instead in order to keep the object on the undo list.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Purge(
	uint runtimeSerialNumber
)
```

**VB**<br />
``` VB
Public Function Purge ( 
	runtimeSerialNumber As UInteger
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>runtimeSerialNumber</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />A runtime serial number of the object that will be deleted.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the object was purged; otherwise false.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_Purge">Purge Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />