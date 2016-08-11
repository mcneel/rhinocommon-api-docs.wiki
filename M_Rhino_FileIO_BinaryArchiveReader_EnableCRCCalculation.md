# BinaryArchiveReader.EnableCRCCalculation Method 
 

Expert user function to control CRC calculation while reading and writing. Typically this is used when seeking around and reading/writing information in non-serial order.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool EnableCRCCalculation(
	bool enable
)
```

**VB**<br />
``` VB
Public Function EnableCRCCalculation ( 
	enable As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>enable</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="enable"/> documentation for "M:Rhino.FileIO.BinaryArchiveReader.EnableCRCCalculation(System.Boolean)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />Current state of CRC calculation. Use the returned value to restore the CRC calculation setting after you are finished doing your fancy pants expert IO.

## See Also


#### Reference
<a href="T_Rhino_FileIO_BinaryArchiveReader">BinaryArchiveReader Class</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />