# PlugIn.ShouldCallWriteDocument Method 
 

Called whenever a Rhino is about to save a .3dm file. If you want to save plug-in document data when a model is saved in a version 5 .3dm file, then you must override this function to return true and you must override WriteDocument().

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual bool ShouldCallWriteDocument(
	FileWriteOptions options
)
```

**VB**<br />
``` VB
Protected Overridable Function ShouldCallWriteDocument ( 
	options As FileWriteOptions
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="T_Rhino_FileIO_FileWriteOptions">Rhino.FileIO.FileWriteOptions</a><br />The file write options, such as "include preview image" and "include render meshes".</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the plug-in wants to save document user data in the version 5 .3dm file. The default returns false.

## See Also


#### Reference
<a href="T_Rhino_PlugIns_PlugIn">PlugIn Class</a><br /><a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />