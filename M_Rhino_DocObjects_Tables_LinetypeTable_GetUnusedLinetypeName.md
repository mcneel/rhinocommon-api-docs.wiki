# LinetypeTable.GetUnusedLinetypeName Method 
 

Obsolete. Use the other overload. Gets unused linetype name used as default when creating new linetypes.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public string GetUnusedLinetypeName(
	bool ignoreDeleted
)
```

**VB**<br />
``` VB
Public Function GetUnusedLinetypeName ( 
	ignoreDeleted As Boolean
) As String
```


#### Parameters
&nbsp;<dl><dt>ignoreDeleted</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If this is true then a name used by a deleted linetype is allowed.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The unused linetype name.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_LinetypeTable">LinetypeTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />