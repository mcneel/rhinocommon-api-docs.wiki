# InstanceObject.UsesDefinition Method 
 

Determine if this reference uses an instance definition

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool UsesDefinition(
	int definitionIndex,
	out int nestingLevel
)
```

**VB**<br />
``` VB
Public Function UsesDefinition ( 
	definitionIndex As Integer,
	<OutAttribute> ByRef nestingLevel As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>definitionIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="definitionIndex"/> documentation for "M:Rhino.DocObjects.InstanceObject.UsesDefinition(System.Int32,System.Int32@)"\]</dd><dt>nestingLevel</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />If the instance definition is used, this is the definition's nesting depth</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true or false depending on if the deifinition is used

## See Also


#### Reference
<a href="T_Rhino_DocObjects_InstanceObject">InstanceObject Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />