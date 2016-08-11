# MaterialTable.Add Method (Material, Boolean)
 

Adds a new material to the table based on a given material.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int Add(
	Material material,
	bool reference
)
```

**VB**<br />
``` VB
Public Function Add ( 
	material As Material,
	reference As Boolean
) As Integer
```


#### Parameters
&nbsp;<dl><dt>material</dt><dd>Type: <a href="T_Rhino_DocObjects_Material">Rhino.DocObjects.Material</a><br />A model of the material to be added.</dd><dt>reference</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if this material is supposed to be a reference material. Reference materials are not saved in the file.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The position of the new material in the table.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_MaterialTable">MaterialTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_MaterialTable_Add">Add Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />