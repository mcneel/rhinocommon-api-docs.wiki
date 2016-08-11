# EarthAnchorPoint.GetModelToEarthTransform Method 
 

Gets a transformation from model coordinates to earth coordinates. This transformation assumes the model is small enough that the curvature of the earth can be ignored.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Transform GetModelToEarthTransform(
	UnitSystem modelUnitSystem
)
```

**VB**<br />
``` VB
Public Function GetModelToEarthTransform ( 
	modelUnitSystem As UnitSystem
) As Transform
```


#### Parameters
&nbsp;<dl><dt>modelUnitSystem</dt><dd>Type: <a href="T_Rhino_UnitSystem">Rhino.UnitSystem</a><br />The model unit system.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Transform">Transform</a><br />Transform on success. Inalid Transform on error.

## Remarks
If M is a point in model coordinates and E = model_to_earth*M, then E.x = latitude in decimal degrees E.y = longitude in decimal degrees E.z = elevation in meters above mean sea level Because the earth is not flat, there is a small amount of error when using a linear transformation to calculate oblate spherical coordinates. This error is small. If the distance from P to M is d meters, then the approximation error is latitude error <= longitude error <= elevation error <= 6379000*((1 + (d/6356000)^2)-1) meters In particular, if every point in the model is within 1000 meters of the m_model_basepoint, then the maximum approximation errors are latitude error <= longitude error <= elevation error <= 8 centimeters.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_EarthAnchorPoint">EarthAnchorPoint Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />