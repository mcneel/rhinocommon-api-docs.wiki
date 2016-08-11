# InstanceDefinitionTable.Compact Method 
 

Purge deleted instance definition information that is not in use. This function is time consuming and should be used in a thoughtful manner.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void Compact(
	bool ignoreUndoReferences
)
```

**VB**<br />
``` VB
Public Sub Compact ( 
	ignoreUndoReferences As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>ignoreUndoReferences</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If false, then deleted instance definition information that could possibly be undeleted by the Undo command will not be deleted. If true, then all deleted instance definition information is deleted.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_InstanceDefinitionTable">InstanceDefinitionTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />