# LayerTable.AddReferenceLayer Method (Layer)
 

Adds a new reference layer with specified definition to the layer table Reference layers are not saved in files.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int AddReferenceLayer(
	Layer layer
)
```

**VB**<br />
``` VB
Public Function AddReferenceLayer ( 
	layer As Layer
) As Integer
```


#### Parameters
&nbsp;<dl><dt>layer</dt><dd>Type: <a href="T_Rhino_DocObjects_Layer">Rhino.DocObjects.Layer</a><br />definition of new layer. The information in layer is copied. If layer.Name is empty the a unique name of the form "Layer 01" will be automatically created.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />>=0 index of new layer -1 layer not added because a layer with that name already exists.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_LayerTable">LayerTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_LayerTable_AddReferenceLayer">AddReferenceLayer Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />