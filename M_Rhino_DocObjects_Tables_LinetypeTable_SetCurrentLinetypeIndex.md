# LinetypeTable.SetCurrentLinetypeIndex Method 
 

At all times, there is a "current" linetype. Unless otherwise specified, new objects are assigned to the current linetype. The current linetype is never deleted.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool SetCurrentLinetypeIndex(
	int linetypeIndex,
	bool quiet
)
```

**VB**<br />
``` VB
Public Function SetCurrentLinetypeIndex ( 
	linetypeIndex As Integer,
	quiet As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>linetypeIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Value for new current linetype. 0 <= linetypeIndex < LinetypeTable.Count.</dd><dt>quiet</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if true, then no warning message box pops up if the current linetype request can't be satisfied.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if current linetype index successfully set.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_LinetypeTable">LinetypeTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />