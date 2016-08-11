# PlugIn.ReadDocument Method 
 

Called whenever a Rhino document is being loaded and plug-in user data was encountered written by a plug-in with this plug-in's GUID.

**Namespace:**&nbsp;<a href="N_Rhino_PlugIns">Rhino.PlugIns</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual void ReadDocument(
	RhinoDoc doc,
	BinaryArchiveReader archive,
	FileReadOptions options
)
```

**VB**<br />
``` VB
Protected Overridable Sub ReadDocument ( 
	doc As RhinoDoc,
	archive As BinaryArchiveReader,
	options As FileReadOptions
)
```


#### Parameters
&nbsp;<dl><dt>doc</dt><dd>Type: <a href="T_Rhino_RhinoDoc">Rhino.RhinoDoc</a><br />A Rhino document that is being loaded.</dd><dt>archive</dt><dd>Type: <a href="T_Rhino_FileIO_BinaryArchiveReader">Rhino.FileIO.BinaryArchiveReader</a><br />OpenNURBS file archive object Rhino is using to read this file. Use BinaryArchiveReader.Read*() functions to read plug-in data. If any BinaryArchive.Read*() functions throws an exception then archive.ReadErrorOccurve will be true and you should immediately return.</dd><dt>options</dt><dd>Type: <a href="T_Rhino_FileIO_FileReadOptions">Rhino.FileIO.FileReadOptions</a><br />Describes what is being written.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_PlugIns_PlugIn">PlugIn Class</a><br /><a href="N_Rhino_PlugIns">Rhino.PlugIns Namespace</a><br />