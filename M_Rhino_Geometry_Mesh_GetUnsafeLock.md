# Mesh.GetUnsafeLock Method 
 

Allows to obtain unsafe pointers to the underlying unmanaged data structures of the mesh.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public MeshUnsafeLock GetUnsafeLock(
	bool writable
)
```

**VB**<br />
``` VB
Public Function GetUnsafeLock ( 
	writable As Boolean
) As MeshUnsafeLock
```


#### Parameters
&nbsp;<dl><dt>writable</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if user will need to write onto the structure. false otherwise.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_MeshUnsafeLock">MeshUnsafeLock</a><br />A lock that needs to be released.

## Remarks
The lock implements the IDisposable interface, and one call of its <a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose()</a> or <a href="M_Rhino_Geometry_Mesh_ReleaseUnsafeLock">ReleaseUnsafeLock(MeshUnsafeLock)</a> will update the data structure as required. This can be achieved with a using statement (Using in Vb.Net).

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />