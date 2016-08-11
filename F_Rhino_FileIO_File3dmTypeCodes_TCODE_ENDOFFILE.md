# File3dmTypeCodes.TCODE_ENDOFFILE Field
 

(0x00007FFF) The TCODE_ENDOFFILE is the last chunk in the file and the first 4 bytes of information in this chunk is an integer that contains the file length. This chunk was added in February 2000 and files written with code released earlier than this will not have this termination block.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public const uint TCODE_ENDOFFILE = 32767
```

**VB**<br />
``` VB
Public Const TCODE_ENDOFFILE As UInteger = 32767
```


#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dmTypeCodes">File3dmTypeCodes Class</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />