# Interop.CreateFromNativePointer Method 
 

Constructs a RhinoCommon Geometry class from a given ON_Geomety*. The ON_Geometry* must be declared on the heap and its lifetime becomes controlled by RhinoCommon.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static GeometryBase CreateFromNativePointer(
	IntPtr pGeometry
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromNativePointer ( 
	pGeometry As IntPtr
) As GeometryBase
```


#### Parameters
&nbsp;<dl><dt>pGeometry</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5he14kz8" target="_blank">System.IntPtr</a><br />ON_Geometry*</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a><br />The appropriate geometry class in RhinoCommon on success.

## See Also


#### Reference
<a href="T_Rhino_Runtime_Interop">Interop Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />