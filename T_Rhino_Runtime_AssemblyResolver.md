# AssemblyResolver Class
 

Assembly Resolver for the Rhino App Domain.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Runtime.AssemblyResolver<br />
**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static class AssemblyResolver
```

**VB**<br />
``` VB
Public NotInheritable Class AssemblyResolver
```

The AssemblyResolver type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_AssemblyResolver_AddSearchFile">AddSearchFile</a></td><td>
Register another file with the Assembly Resolver. File must be a .NET assembly, so it should probably be a dll, rhp or exe.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_AssemblyResolver_AddSearchFolder">AddSearchFolder</a></td><td>
Register a custom folder with the Assembly Resolver. Folders will be searched recursively, so this could potentially be a very expensive operation. If at all possible, you should consider only registering individual files.</td></tr></table>&nbsp;
<a href="#assemblyresolver-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />