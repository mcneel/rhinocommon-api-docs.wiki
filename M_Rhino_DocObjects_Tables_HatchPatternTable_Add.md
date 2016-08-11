# HatchPatternTable.Add Method 
 

Adds a new hatch pattern with specified definition to the table.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int Add(
	HatchPattern pattern
)
```

**VB**<br />
``` VB
Public Function Add ( 
	pattern As HatchPattern
) As Integer
```


#### Parameters
&nbsp;<dl><dt>pattern</dt><dd>Type: <a href="T_Rhino_DocObjects_HatchPattern">Rhino.DocObjects.HatchPattern</a><br />definition of new hatch pattern. The information in pattern is copied. If patern.Name is empty the a unique name of the form "HatchPattern 01" will be automatically created.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />>=0 index of new hatch pattern -1 not added because a hatch pattern with that name already exists or some other problem occured.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_HatchPatternTable">HatchPatternTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />