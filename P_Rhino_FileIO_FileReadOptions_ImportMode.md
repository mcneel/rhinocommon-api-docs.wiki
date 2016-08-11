# FileReadOptions.ImportMode Property 
 

true means we are merging whatever is being read into an existing document. This means you need to consider things like: 
If the information being read is in a different unit system, it should be scaled if UseScaleGeometry is true.

There can be existing layers, fonts, materials, dimension styles, hatch patterns, and so on with the same name as items being read from the file.


**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool ImportMode { get; set; }
```

**VB**<br />
``` VB
Public Property ImportMode As Boolean
	Get
	Set
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## See Also


#### Reference
<a href="T_Rhino_FileIO_FileReadOptions">FileReadOptions Class</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />