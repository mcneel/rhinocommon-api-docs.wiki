# Hatch.CreateDisplayGeometry Method 
 

Generate geometry that would be used to draw the hatch with a given hatch pattern

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void CreateDisplayGeometry(
	HatchPattern pattern,
	double patternScale,
	out Curve[] bounds,
	out Line[] lines,
	out Brep solidBrep
)
```

**VB**<br />
``` VB
Public Sub CreateDisplayGeometry ( 
	pattern As HatchPattern,
	patternScale As Double,
	<OutAttribute> ByRef bounds As Curve(),
	<OutAttribute> ByRef lines As Line(),
	<OutAttribute> ByRef solidBrep As Brep
)
```


#### Parameters
&nbsp;<dl><dt>pattern</dt><dd>Type: <a href="T_Rhino_DocObjects_HatchPattern">Rhino.DocObjects.HatchPattern</a><br />\[Missing <param name="pattern"/> documentation for "M:Rhino.Geometry.Hatch.CreateDisplayGeometry(Rhino.DocObjects.HatchPattern,System.Double,Rhino.Geometry.Curve[]@,Rhino.Geometry.Line[]@,Rhino.Geometry.Brep@)"\]</dd><dt>patternScale</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />\[Missing <param name="patternScale"/> documentation for "M:Rhino.Geometry.Hatch.CreateDisplayGeometry(Rhino.DocObjects.HatchPattern,System.Double,Rhino.Geometry.Curve[]@,Rhino.Geometry.Line[]@,Rhino.Geometry.Brep@)"\]</dd><dt>bounds</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a>[]<br />\[Missing <param name="bounds"/> documentation for "M:Rhino.Geometry.Hatch.CreateDisplayGeometry(Rhino.DocObjects.HatchPattern,System.Double,Rhino.Geometry.Curve[]@,Rhino.Geometry.Line[]@,Rhino.Geometry.Brep@)"\]</dd><dt>lines</dt><dd>Type: <a href="T_Rhino_Geometry_Line">Rhino.Geometry.Line</a>[]<br />\[Missing <param name="lines"/> documentation for "M:Rhino.Geometry.Hatch.CreateDisplayGeometry(Rhino.DocObjects.HatchPattern,System.Double,Rhino.Geometry.Curve[]@,Rhino.Geometry.Line[]@,Rhino.Geometry.Brep@)"\]</dd><dt>solidBrep</dt><dd>Type: <a href="T_Rhino_Geometry_Brep">Rhino.Geometry.Brep</a><br />\[Missing <param name="solidBrep"/> documentation for "M:Rhino.Geometry.Hatch.CreateDisplayGeometry(Rhino.DocObjects.HatchPattern,System.Double,Rhino.Geometry.Curve[]@,Rhino.Geometry.Line[]@,Rhino.Geometry.Brep@)"\]</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Hatch">Hatch Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />