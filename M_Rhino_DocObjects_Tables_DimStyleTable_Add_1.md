# DimStyleTable.Add Method (String, Boolean)
 

Adds a new AnnotationStyle to the document. The new AnnotationStyle will be initialized with the current default AnnotationStyle properties.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int Add(
	string name,
	bool reference
)
```

**VB**<br />
``` VB
Public Function Add ( 
	name As String,
	reference As Boolean
) As Integer
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the new AnnotationStyle. If null or empty, Rhino automatically generates the name.</dd><dt>reference</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if true the dimstyle will not be saved in files.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />index of new AnnotationStyle.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_DimStyleTable">DimStyleTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_DimStyleTable_Add">Add Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />