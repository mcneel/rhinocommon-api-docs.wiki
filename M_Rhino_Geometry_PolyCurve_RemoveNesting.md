# PolyCurve.RemoveNesting Method 
 

Explodes nested polycurve segments and reconstructs this curve from the shattered remains. The result will have not have any PolyCurves as segments but it will have identical locus and parameterization.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool RemoveNesting()
```

**VB**<br />
``` VB
Public Function RemoveNesting As Boolean
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if any nested PolyCurve was found and absorbed, false if no PolyCurve segments could be found.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_PolyCurve">PolyCurve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br /><a href="P_Rhino_Geometry_PolyCurve_IsNested">PolyCurve.IsNested</a><br />