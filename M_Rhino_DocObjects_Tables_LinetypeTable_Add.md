# LinetypeTable.Add Method (Linetype)
 

Adds a new linetype with specified definition to the linetype table.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int Add(
	Linetype linetype
)
```

**VB**<br />
``` VB
Public Function Add ( 
	linetype As Linetype
) As Integer
```


#### Parameters
&nbsp;<dl><dt>linetype</dt><dd>Type: <a href="T_Rhino_DocObjects_Linetype">Rhino.DocObjects.Linetype</a><br />Definition of new linetype. The information in linetype is copied. If linetype.Name is empty then a unique name of the form "Linetype 01" will be automatically created.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Index of newline type or -1 on error.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_LinetypeTable">LinetypeTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_LinetypeTable_Add">Add Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />