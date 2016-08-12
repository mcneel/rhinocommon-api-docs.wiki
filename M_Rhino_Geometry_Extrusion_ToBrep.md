# Extrusion.ToBrep Method (Boolean)
 

Constructs a brep form of the extrusion. The outer profile is always the first face of the brep. If there are inner profiles, additional brep faces are created for each profile. If the outer profile is closed, then end caps are added as the last two faces of the brep.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Brep ToBrep(
	bool splitKinkyFaces
)
```

**VB**<br />
``` VB
Public Function ToBrep ( 
	splitKinkyFaces As Boolean
) As Brep
```


#### Parameters
&nbsp;<dl><dt>splitKinkyFaces</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true and the profiles have kinks, then the faces corresponding to those profiles are split so they will be G1.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a><br />A brep with a similar shape like this extrustion, or null on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Extrusion">Extrusion Class</a><br /><a href="Overload_Rhino_Geometry_Extrusion_ToBrep">ToBrep Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />