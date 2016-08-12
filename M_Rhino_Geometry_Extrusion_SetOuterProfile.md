# Extrusion.SetOuterProfile Method 
 

Sets the outer profile of the extrusion.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool SetOuterProfile(
	Curve outerProfile,
	bool cap
)
```

**VB**<br />
``` VB
Public Function SetOuterProfile ( 
	outerProfile As Curve,
	cap As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>outerProfile</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />curve in the XY plane or a 2D curve.</dd><dt>cap</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If outerProfile is a closed curve, then cap determines if the extrusion has end caps. If outerProfile is an open curve, cap is ignored.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the profile was set. If the outer profile is closed, then the extrusion may also have inner profiles. If the outer profile is open, the extrusion may not have inner profiles. If the extrusion already has a profile, the set will fail.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Extrusion">Extrusion Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />