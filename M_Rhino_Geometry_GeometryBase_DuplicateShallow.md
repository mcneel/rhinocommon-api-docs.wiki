# GeometryBase.DuplicateShallow Method 
 

Constructs a light copy of this object. By "light", it is meant that the same underlying data is used until something is done to attempt to change it. For example, you could have a shallow copy of a very heavy mesh object and the same underlying data will be used when doing things like inspecting the number of faces on the mesh. If you modify the location of one of the mesh vertices, the shallow copy will create a full duplicate of the underlying mesh data and the shallow copy will become a deep copy.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public GeometryBase DuplicateShallow()
```

**VB**<br />
``` VB
Public Function DuplicateShallow As GeometryBase
```


#### Return Value
Type: <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a><br />An object of the same type as this object. 
This behavior is overridden by implementing classes.


## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_GeometryBase">GeometryBase Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />