# InstanceDefinitionTable.MakeSourcePathRelative Method 
 

Obsolete method that always returns false. Marks the source path for a linked instance definition as relative or absolute.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool MakeSourcePathRelative(
	InstanceDefinition idef,
	bool relative,
	bool quiet
)
```

**VB**<br />
``` VB
Public Function MakeSourcePathRelative ( 
	idef As InstanceDefinition,
	relative As Boolean,
	quiet As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>idef</dt><dd>Type: <a href="T_Rhino_DocObjects_InstanceDefinition">Rhino.DocObjects.InstanceDefinition</a><br />The instance definition to be marked.</dd><dt>relative</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />
If true, the path should be considered as relative.

If false, the path should be considered as absolute.</dd><dt>quiet</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, then message boxes about erroneous parameters will not be shown.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the instance definition could be modified.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_InstanceDefinitionTable">InstanceDefinitionTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />