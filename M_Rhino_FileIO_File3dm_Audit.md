# File3dm.Audit Method 
 

This function is only kept for forward assembly compatibility.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int Audit(
	bool attemptRepair,
	out int repairCount,
	out string errors,
	out int[] warnings
)
```

**VB**<br />
``` VB
Public Function Audit ( 
	attemptRepair As Boolean,
	<OutAttribute> ByRef repairCount As Integer,
	<OutAttribute> ByRef errors As String,
	<OutAttribute> ByRef warnings As Integer()
) As Integer
```


#### Parameters
&nbsp;<dl><dt>attemptRepair</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Ignored.</dd><dt>repairCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Is set to 0.</dd><dt>errors</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Contains no meaninful error.</dd><dt>warnings</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a>[]<br />Is set to null.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Returns 0.

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dm">File3dm Class</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />