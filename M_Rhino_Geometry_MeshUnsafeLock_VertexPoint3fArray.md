# MeshUnsafeLock.VertexPoint3fArray Method 
 

Retrieves a pointer to the raw mesh vertex array, which uses coordinates defined with single precision floating point numbers.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Point3f* VertexPoint3fArray(
	out int length
)
```

**VB**<br />
``` VB

```


#### Parameters
&nbsp;<dl><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The length of the array. This value is returned by reference (out in C#).</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3f">Point3f</a>*<br />The beginning of the vertex array. Item 0 is the first vertex, and item length-1 is the last valid one.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_MeshUnsafeLock">MeshUnsafeLock Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />