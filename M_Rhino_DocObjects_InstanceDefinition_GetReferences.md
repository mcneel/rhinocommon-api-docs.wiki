# InstanceDefinition.GetReferences Method 
 

Gets a list of the CRhinoInstanceObjects (inserts) that contains a reference this instance definition.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public InstanceObject[] GetReferences(
	int wheretoLook
)
```

**VB**<br />
``` VB
Public Function GetReferences ( 
	wheretoLook As Integer
) As InstanceObject()
```


#### Parameters
&nbsp;<dl><dt>wheretoLook</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />
0 = get top level references in active document.

1 = get top level and nested references in active document.

2 = check for references from other instance definitions.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_InstanceObject">InstanceObject</a>[]<br />An array of instance objects. The returned array can be empty, but not null.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_InstanceDefinition">InstanceDefinition Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />