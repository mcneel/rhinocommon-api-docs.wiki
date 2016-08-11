# Brep.TryConvertBrep Method 
 

Attempts to convert a generic Geometry object into a Brep.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Brep TryConvertBrep(
	GeometryBase geometry
)
```

**VB**<br />
``` VB
Public Shared Function TryConvertBrep ( 
	geometry As GeometryBase
) As Brep
```


#### Parameters
&nbsp;<dl><dt>geometry</dt><dd>Type: <a href="T_Rhino_Geometry_GeometryBase">Rhino.Geometry.GeometryBase</a><br />Geometry to convert, not all types of GeometryBase can be represented by BReps.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a><br />Brep if a brep form could be created or null if this is not possible. If geometry was of type Brep to begin with, the same object is returned, i.e. it is not duplicated.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />