# RhinoDoc.ReadFileVersion Method 
 

Returns the file version of the current document. Use this function to determine which version of Rhino last saved the document.

**Namespace:**&nbsp;<a href="N_Rhino">Rhino</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public int ReadFileVersion()
```

**VB**<br />
``` VB
Public Function ReadFileVersion As Integer
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The file version (e.g. 1, 2, 3, 4, etc.) or -1 if the document has not been read from disk.

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_RhinoDoc">RhinoDoc Class</a><br /><a href="N_Rhino">Rhino Namespace</a><br />