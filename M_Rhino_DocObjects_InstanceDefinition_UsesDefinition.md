# InstanceDefinition.UsesDefinition Method 
 

Determines if this instance definition contains a reference to another instance definition.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int UsesDefinition(
	int otherIdefIndex
)
```

**VB**<br />
``` VB
Public Function UsesDefinition ( 
	otherIdefIndex As Integer
) As Integer
```


#### Parameters
&nbsp;<dl><dt>otherIdefIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />index of another instance definition.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />0 no 1 other_idef_index is the index of this instance definition >1 This InstanceDefinition uses the instance definition and the returned value is the nesting depth.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_InstanceDefinition">InstanceDefinition Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />