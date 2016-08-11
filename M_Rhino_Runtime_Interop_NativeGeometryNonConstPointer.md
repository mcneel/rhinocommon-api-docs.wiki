# Interop.NativeGeometryNonConstPointer Method 
 

Returns the underlying non-const ON_Geometry* for a RhinoCommon class. You should only be interested in using this function if you are writing C++ code.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static IntPtr NativeGeometryNonConstPointer(
	GeometryBase geometry
)
```

**VB**<br />
``` VB
Public Shared Function NativeGeometryNonConstPointer ( 
	geometry As GeometryBase
) As IntPtr
```


#### Parameters
&nbsp;<dl><dt>geometry</dt><dd>Type: <a href="T_Rhino_Geometry_GeometryBase">Rhino.Geometry.GeometryBase</a><br />A geometry object. This can be null and in such a case <a href="http://msdn2.microsoft.com/en-us/library/c61h0w61" target="_blank">Zero</a> is returned.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">IntPtr</a><br />A pointer to the non-const geometry.

## See Also


#### Reference
<a href="T_Rhino_Runtime_Interop">Interop Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />