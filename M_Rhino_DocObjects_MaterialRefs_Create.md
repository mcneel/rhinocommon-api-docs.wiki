# MaterialRefs.Create Method 
 

Call this method to create a MaterialRef which can be used when calling one of the Add methods.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public MaterialRef Create(
	MaterialRefCreateParams createParams
)
```

**VB**<br />
``` VB
Public Function Create ( 
	createParams As MaterialRefCreateParams
) As MaterialRef
```


#### Parameters
&nbsp;<dl><dt>createParams</dt><dd>Type: <a href="T_Rhino_DocObjects_MaterialRefCreateParams">Rhino.DocObjects.MaterialRefCreateParams</a><br />Values used to initialize the MaterialRef</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_MaterialRef">MaterialRef</a><br />A temporary MaterialRef object, the caller is responsible for disposing of this object.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_MaterialRefs">MaterialRefs Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />