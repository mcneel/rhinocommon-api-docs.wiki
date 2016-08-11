# Curve.HasNurbsForm Method 
 

Does a NURBS curve representation of this curve exist?

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int HasNurbsForm()
```

**VB**<br />
``` VB
Public Function HasNurbsForm As Integer
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />0 unable to create NURBS representation with desired accuracy. 1 success - NURBS parameterization matches the curve's to the desired accuracy 2 success - NURBS point locus matches the curve's and the domain of the NURBS curve is correct. However, This curve's parameterization and the NURBS curve parameterization may not match. This situation happens when getting NURBS representations of curves that have a transendental parameterization like circles.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />