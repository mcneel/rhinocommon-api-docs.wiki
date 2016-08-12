# Curve.GetConicSectionType Method (Point3d, Point3d, Point3d)
 

Returns the type of conic section based on the curve's shape.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public ConicSectionType GetConicSectionType(
	out Point3d focus1,
	out Point3d focus2,
	out Point3d center
)
```

**VB**<br />
``` VB
Public Function GetConicSectionType ( 
	<OutAttribute> ByRef focus1 As Point3d,
	<OutAttribute> ByRef focus2 As Point3d,
	<OutAttribute> ByRef center As Point3d
) As ConicSectionType
```


#### Parameters
&nbsp;<dl><dt>focus1</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The first focus point, if applicable.</dd><dt>focus2</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The second focus point, if applicable.</dd><dt>center</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />The center point, if applicable.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_ConicSectionType">ConicSectionType</a><br />\[Missing <returns> documentation for "M:Rhino.Geometry.Curve.GetConicSectionType(Rhino.Geometry.Point3d@,Rhino.Geometry.Point3d@,Rhino.Geometry.Point3d@)"\]

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="Overload_Rhino_Geometry_Curve_GetConicSectionType">GetConicSectionType Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />