# InstanceDefinition.InUse Method 
 

Determines whether the instance definition is referenced.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool InUse(
	int wheretoLook
)
```

**VB**<br />
``` VB
Public Function InUse ( 
	wheretoLook As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>wheretoLook</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />
0 = check for top level references in active document.

1 = check for top level and nested references in active document.

2 = check for references in other instance definitions.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the instance definition is used; otherwise false.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_InstanceDefinition">InstanceDefinition Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />