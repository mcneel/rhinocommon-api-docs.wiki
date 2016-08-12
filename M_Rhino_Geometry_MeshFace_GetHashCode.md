# MeshFace.GetHashCode Method 
 

Returns a runtime-stable hashcode for the current mesh face. You are not allowed to rely on persistance of this hashcode in serialization, but for each version of RhinoCommon, this hashcode will be the same for each mesh face.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public override int GetHashCode()
```

**VB**<br />
``` VB
Public Overrides Function GetHashCode As Integer
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />A non-unique integer that represents this mesh face.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_MeshFace">MeshFace Structure</a><br /><a href="Overload_Rhino_Geometry_MeshFace_GetHashCode">GetHashCode Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />