# InstanceDefinitionTable.ModifySourceArchive Method 
 

If the instance definition is linked or embedded, use SetSource to specify the source archive.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool ModifySourceArchive(
	int idefIndex,
	string sourceArchive,
	InstanceDefinitionUpdateType updateType,
	bool quiet
)
```

**VB**<br />
``` VB
Public Function ModifySourceArchive ( 
	idefIndex As Integer,
	sourceArchive As String,
	updateType As InstanceDefinitionUpdateType,
	quiet As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>idefIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index of the instance definition to be modified.</dd><dt>sourceArchive</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The new source archive file name.</dd><dt>updateType</dt><dd>Type: <a href="T_Rhino_DocObjects_InstanceDefinitionUpdateType">Rhino.DocObjects.InstanceDefinitionUpdateType</a><br />\[Missing <param name="updateType"/> documentation for "M:Rhino.DocObjects.Tables.InstanceDefinitionTable.ModifySourceArchive(System.Int32,System.String,Rhino.DocObjects.InstanceDefinitionUpdateType,System.Boolean)"\]</dd><dt>quiet</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, then message boxes about erroneous parameters will not be shown.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />Returns true if the definition was successfully modified otherwise returns false.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_InstanceDefinitionTable">InstanceDefinitionTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />