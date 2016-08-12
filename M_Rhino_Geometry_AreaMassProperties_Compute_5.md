# AreaMassProperties.Compute Method (Surface)
 

Computes an AreaMassProperties for a surface.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static AreaMassProperties Compute(
	Surface surface
)
```

**VB**<br />
``` VB
Public Shared Function Compute ( 
	surface As Surface
) As AreaMassProperties
```


#### Parameters
&nbsp;<dl><dt>surface</dt><dd>Type: <a href="T_Rhino_Geometry_Surface">Rhino.Geometry.Surface</a><br />Surface to measure.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_AreaMassProperties">AreaMassProperties</a><br />The AreaMassProperties for the given Surface or null on failure.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>When surface is null.</td></tr></table>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_AreaMassProperties">AreaMassProperties Class</a><br /><a href="Overload_Rhino_Geometry_AreaMassProperties_Compute">Compute Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />