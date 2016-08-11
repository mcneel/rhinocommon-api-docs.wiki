# Interop.FileWriteOptionsConstPointer Method 
 

Returns the underlying const CRhinoFileWriteOptions* for a Rhino.FileIO.FileWriteOptions object. You should only be interested in using this function if you are writing C++ code.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static IntPtr FileWriteOptionsConstPointer(
	FileWriteOptions options
)
```

**VB**<br />
``` VB
Public Shared Function FileWriteOptionsConstPointer ( 
	options As FileWriteOptions
) As IntPtr
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_Rhino_FileIO_FileWriteOptions">Rhino.FileIO.FileWriteOptions</a><br />A FileWriteOptions object.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a><br />A pointer to the Rhino const object.

## See Also


#### Reference
<a href="T_Rhino_Runtime_Interop">Interop Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />