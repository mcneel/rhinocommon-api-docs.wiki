# AssemblyResolver.AddSearchFolder Method 
 

Register a custom folder with the Assembly Resolver. Folders will be searched recursively, so this could potentially be a very expensive operation. If at all possible, you should consider only registering individual files.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static void AddSearchFolder(
	string folder
)
```

**VB**<br />
``` VB
Public Shared Sub AddSearchFolder ( 
	folder As String
)
```


#### Parameters
&nbsp;<dl><dt>folder</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Path of folder to include during Assembly Resolver events.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Runtime_AssemblyResolver">AssemblyResolver Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />