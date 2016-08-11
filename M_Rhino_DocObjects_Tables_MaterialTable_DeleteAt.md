# MaterialTable.DeleteAt Method 
 

Removes a material at a specific position from this material table.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool DeleteAt(
	int materialIndex
)
```

**VB**<br />
``` VB
Public Function DeleteAt ( 
	materialIndex As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>materialIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The position to be removed.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if successful. false if materialIndex is out of range or the material cannot be deleted because it is the current material or because it material contains active geometry.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_MaterialTable">MaterialTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />