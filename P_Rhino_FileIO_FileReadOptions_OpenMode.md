# FileReadOptions.OpenMode Property 
 

true means we are reading the information into an empty document. This means you need to consider things like:
&nbsp;<ul><li>Setting the unit system (if the file has a unit system)</li><li>Creating a default layer if one is not there.</li><li>Setting up appropriate views when you're finished reading.</li></ul>&nbsp;
**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool OpenMode { get; set; }
```

**VB**<br />
``` VB
Public Property OpenMode As Boolean
	Get
	Set
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## See Also


#### Reference
<a href="T_Rhino_FileIO_FileReadOptions">FileReadOptions Class</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />