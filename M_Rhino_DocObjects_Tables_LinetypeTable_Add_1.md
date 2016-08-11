# LinetypeTable.Add Method (String, IEnumerable(Double))
 

Adds a new linetype with specified definition to the linetype table.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int Add(
	string name,
	IEnumerable<double> segmentLengths
)
```

**VB**<br />
``` VB
Public Function Add ( 
	name As String,
	segmentLengths As IEnumerable(Of Double)
) As Integer
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A name for the new linetype.</dd><dt>segmentLengths</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>)<br />Positive values are dashes, negative values are gaps.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Index of new linetype or -1 on error.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_LinetypeTable">LinetypeTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_LinetypeTable_Add">Add Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />