# InstanceDefinitionTable.DestroySourceArchive Method 
 

Destroys all source archive information. Specifically: * <a href="P_Rhino_DocObjects_InstanceDefinition_SourceArchive">SourceArchive</a> is set to the empty string. * SourceRelativePath is set to false * The alternative source archive path is set to the empty string. * Checksum.Zero() is used to private destroy all checksum information. * <a href="P_Rhino_DocObjects_InstanceDefinition_UpdateType">UpdateType</a> is set to <a href="T_Rhino_DocObjects_InstanceDefinitionUpdateType">Static</a>.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool DestroySourceArchive(
	InstanceDefinition definition,
	bool quiet
)
```

**VB**<br />
``` VB
Public Function DestroySourceArchive ( 
	definition As InstanceDefinition,
	quiet As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>definition</dt><dd>Type: <a href="T_Rhino_DocObjects_InstanceDefinition">Rhino.DocObjects.InstanceDefinition</a><br />The instance definition to be modified.</dd><dt>quiet</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, then message boxes about erroneous parameters will not be shown.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />Returns true if the definition was successfully modified otherwise returns false.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_InstanceDefinitionTable">InstanceDefinitionTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />