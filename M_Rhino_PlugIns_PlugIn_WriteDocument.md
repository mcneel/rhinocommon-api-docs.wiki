# PlugIn.WriteDocument Method 
 

Called when Rhino is saving a .3dm file to allow the plug-in to save document user data.

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual void WriteDocument(
	RhinoDoc doc,
	BinaryArchiveWriter archive,
	FileWriteOptions options
)
```

**VB**<br />
``` VB
Protected Overridable Sub WriteDocument ( 
	doc As RhinoDoc,
	archive As BinaryArchiveWriter,
	options As FileWriteOptions
)
```


#### Parameters
&nbsp;<dl><dt>doc</dt><dd>Type: <a href="T_Rhino_RhinoDoc">Rhino.RhinoDoc</a><br />The Rhino document instance that is being saved.</dd><dt>archive</dt><dd>Type: <a href="T_Rhino_FileIO_BinaryArchiveWriter">Rhino.FileIO.BinaryArchiveWriter</a><br />OpenNURBS file archive object Rhino is using to write the file. Use BinaryArchiveWriter.Write*() functions to write plug-in data. OR use the ArchivableDictionary If any BinaryArchiveWriter.Write*() functions throw an exception, then archive.WriteErrorOccured will be true and you should immediately return. Setting archive.WriteErrorOccured to true will cause Rhino to stop saving the file.</dd><dt>options</dt><dd>Type: <a href="T_Rhino_FileIO_FileWriteOptions">Rhino.FileIO.FileWriteOptions</a><br />The file write options, such as "include preview image" and "include render meshes".</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_PlugIns_PlugIn">PlugIn Class</a><br /><a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />