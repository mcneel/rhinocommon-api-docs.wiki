# AssemblyResolver Methods
 

The <a href="T_Rhino_Runtime_AssemblyResolver">AssemblyResolver</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_AssemblyResolver_AddSearchFile">AddSearchFile</a></td><td>
Register another file with the Assembly Resolver. File must be a .NET assembly, so it should probably be a dll, rhp or exe.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Runtime_AssemblyResolver_AddSearchFolder">AddSearchFolder</a></td><td>
Register a custom folder with the Assembly Resolver. Folders will be searched recursively, so this could potentially be a very expensive operation. If at all possible, you should consider only registering individual files.</td></tr></table>&nbsp;
<a href="#assemblyresolver-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Runtime_AssemblyResolver">AssemblyResolver Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />