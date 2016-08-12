# Mesh.GetNgonAndFacesEnumerable Method 
 

Retrieves a complete enumerable, i.e., one that provides an iterator over every face that is present, no matter if defined as a triangle, a quad, or a strictly over-four-sided ngon.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public IEnumerable<MeshNgon> GetNgonAndFacesEnumerable()
```

**VB**<br />
``` VB
Public Function GetNgonAndFacesEnumerable As IEnumerable(Of MeshNgon)
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_Rhino_Geometry_MeshNgon">MeshNgon</a>)<br />The enumerator capable of enumerating through <a href="P_Rhino_Geometry_Mesh_Ngons">Mesh.Ngons</a>> Mesh.Ngons and Faces

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />