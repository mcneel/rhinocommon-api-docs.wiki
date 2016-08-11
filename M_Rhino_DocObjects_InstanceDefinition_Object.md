# InstanceDefinition.Object Method 
 

returns an object used as part of this definition.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public RhinoObject Object(
	int index
)
```

**VB**<br />
``` VB
Public Function Object ( 
	index As Integer
) As RhinoObject
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />0 <= index < ObjectCount.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a><br />Returns an object that is used to define the geometry. Does NOT return an object that references this definition.count the number of references to this instance.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_InstanceDefinition">InstanceDefinition Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />