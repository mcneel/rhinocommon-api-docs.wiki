# ObjectTable.FindByLayer Method (Layer)
 

Finds all RhinoObjects that are in a given layer.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public RhinoObject[] FindByLayer(
	Layer layer
)
```

**VB**<br />
``` VB
Public Function FindByLayer ( 
	layer As Layer
) As RhinoObject()
```


#### Parameters
&nbsp;<dl><dt>layer</dt><dd>Type: <a href="T_Rhino_DocObjects_Layer">Rhino.DocObjects.Layer</a><br />Layer to search.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>[]<br />Array of objects that belong to the specified group or null if no objects could be found.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_ObjectTable_FindByLayer">FindByLayer Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />