# ArchivableDictionary Constructor (Int32, String)
 

Initializes an instance of a dictionary for writing to a 3dm archive.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public ArchivableDictionary(
	int version,
	string name
)
```

**VB**<br />
``` VB
Public Sub New ( 
	version As Integer,
	name As String
)
```


#### Parameters
&nbsp;<dl><dt>version</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />custom version used to help the plug-in developer determine which version of a dictionary is being written. One good way to write version information is to use a date style integer (YYYYMMDD)</dd><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Optional name to associate with this dictionary. NOTE: if this dictionary is set as a subdictionary, the name will be changed to the subdictionary key entry</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Collections_ArchivableDictionary">ArchivableDictionary Class</a><br /><a href="Overload_Rhino_Collections_ArchivableDictionary__ctor">ArchivableDictionary Overload</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />