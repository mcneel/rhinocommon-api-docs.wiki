# NamedConstructionPlaneTable.Item Property 
 

Conceptually, the named construction plane table is an array of ConstructionPlanes and their associated names. The operator[] can be used to get individual ConstructionPlanes.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public ConstructionPlane this[
	int index
] { get; }
```

**VB**<br />
``` VB
Public ReadOnly Default Property Item ( 
	index As Integer
) As ConstructionPlane
	Get
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Zero based array index.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_ConstructionPlane">ConstructionPlane</a><br />A construction plane at the index, or null on error.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_NamedConstructionPlaneTable">NamedConstructionPlaneTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />