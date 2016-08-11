# RhinoObject.IsSubObjectSelected Method 
 

Check sub-object selection state.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool IsSubObjectSelected(
	ComponentIndex componentIndex
)
```

**VB**<br />
``` VB
Public Function IsSubObjectSelected ( 
	componentIndex As ComponentIndex
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>componentIndex</dt><dd>Type: <a href="T_Rhino_Geometry_ComponentIndex">Rhino.Geometry.ComponentIndex</a><br />Index of subobject to check.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the subobject is selected.

## Remarks
A subobject cannot be persistently selected.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_RhinoObject">RhinoObject Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />