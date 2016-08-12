# MeshNgon.GetHashCode Method 
 

Returns a runtime-stable hashcode for the current mesh ngon. You are not allowed to rely on persistance of this hashcode in serialization, but for each instance of the application, this hashcode will be the same for ngons with identical vertex and face lists.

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
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />A non-unique integer that represents this mesh ngon.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_MeshNgon">MeshNgon Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />