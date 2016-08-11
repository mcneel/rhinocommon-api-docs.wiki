# Brep.GetWireframe Method 
 

Constructs all the Wireframe curves for this Brep.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Curve[] GetWireframe(
	int density
)
```

**VB**<br />
``` VB
Public Function GetWireframe ( 
	density As Integer
) As Curve()
```


#### Parameters
&nbsp;<dl><dt>density</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Wireframe density. Valid values range between -1 and 99.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a>[]<br />An array of Wireframe curves or null on failure.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />