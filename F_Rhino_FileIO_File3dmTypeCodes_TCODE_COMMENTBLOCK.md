# File3dmTypeCodes.TCODE_COMMENTBLOCK Field
 

(0x00000001) The TCODE_COMMENTBLOCK is the first chunk in the file, starts 32 bytes into the file, and contains text information terminated with a ^m_z. This ^m_z and contents of this chunk were expanded in February 2000. Files written with code released earlier than this will not have the ^m_z.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public const uint TCODE_COMMENTBLOCK = 1
```

**VB**<br />
``` VB
Public Const TCODE_COMMENTBLOCK As UInteger = 1
```


#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dmTypeCodes">File3dmTypeCodes Class</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />