# InstanceDefinition.SkipNestedLinkedDefinitions Property 
 

Controls how much geometry is read when a linked InstanceDefinition is updated.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool SkipNestedLinkedDefinitions { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property SkipNestedLinkedDefinitions As Boolean
	Get
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />If this returns true then nested linked InstanceDefinition objects will be skipped otherwise; read everything, included nested linked InstanceDefinition objects

## See Also


#### Reference
<a href="T_Rhino_DocObjects_InstanceDefinition">InstanceDefinition Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />