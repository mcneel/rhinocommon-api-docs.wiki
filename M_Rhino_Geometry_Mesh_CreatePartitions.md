# Mesh.CreatePartitions Method 
 

In ancient times (or modern smartphone times), some rendering engines were only able to process small batches of triangles and the CreatePartitions() function was provided to partition the mesh into subsets of vertices and faces that those rendering engines could handle.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool CreatePartitions(
	int maximumVertexCount,
	int maximumTriangleCount
)
```

**VB**<br />
``` VB
Public Function CreatePartitions ( 
	maximumVertexCount As Integer,
	maximumTriangleCount As Integer
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>maximumVertexCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="maximumVertexCount"/> documentation for "M:Rhino.Geometry.Mesh.CreatePartitions(System.Int32,System.Int32)"\]</dd><dt>maximumTriangleCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="maximumTriangleCount"/> documentation for "M:Rhino.Geometry.Mesh.CreatePartitions(System.Int32,System.Int32)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />