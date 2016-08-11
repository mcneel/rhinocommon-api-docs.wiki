# AssemblyResolver.AddSearchFile Method 
 

Register another file with the Assembly Resolver. File must be a .NET assembly, so it should probably be a dll, rhp or exe.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static void AddSearchFile(
	string file
)
```

**VB**<br />
``` VB
Public Shared Sub AddSearchFile ( 
	file As String
)
```


#### Parameters
&nbsp;<dl><dt>file</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Path of file to include during Assembly Resolver events.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Runtime_AssemblyResolver">AssemblyResolver Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />