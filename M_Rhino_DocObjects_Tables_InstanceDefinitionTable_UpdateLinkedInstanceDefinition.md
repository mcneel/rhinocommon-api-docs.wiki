# InstanceDefinitionTable.UpdateLinkedInstanceDefinition Method 
 

Read the objects from a file and use them as the instance's definition geometry.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool UpdateLinkedInstanceDefinition(
	int idefIndex,
	string filename,
	bool updateNestedLinks,
	bool quiet
)
```

**VB**<br />
``` VB
Public Function UpdateLinkedInstanceDefinition ( 
	idefIndex As Integer,
	filename As String,
	updateNestedLinks As Boolean,
	quiet As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>idefIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />zero based index of instance definition to delete. This must be in the range 0 <= idefIndex < InstanceDefinitionTable.Count.</dd><dt>filename</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />name of file (can be any type of file that Rhino or a plug-in can read)</dd><dt>updateNestedLinks</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true and the instance definition referes to a linked instance definition, that needs to be updated, then the nested defition is also updated. If false, nested updates are skipped.</dd><dt>quiet</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="quiet"/> documentation for "M:Rhino.DocObjects.Tables.InstanceDefinitionTable.UpdateLinkedInstanceDefinition(System.Int32,System.String,System.Boolean,System.Boolean)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:Rhino.DocObjects.Tables.InstanceDefinitionTable.UpdateLinkedInstanceDefinition(System.Int32,System.String,System.Boolean,System.Boolean)"\]

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_InstanceDefinitionTable">InstanceDefinitionTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />