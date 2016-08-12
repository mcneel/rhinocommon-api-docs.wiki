# VolumeMassProperties.CentroidCoordinatesMomentsOfInertia Property 
 

Moments of inertia with respect to centroid coordinate system. X = integral of ((y-y0)^2 + (z-z0)^2) dm Y = integral of ((z-z0)^2 + (x-x0)^2) dm Z = integral of ((z-z0)^2 + (y-y0)^2) dm where (x0,y0,z0) = centroid.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Vector3d CentroidCoordinatesMomentsOfInertia { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property CentroidCoordinatesMomentsOfInertia As Vector3d
	Get
```


#### Property Value
Type: <a href="T_Rhino_Geometry_Vector3d">Vector3d</a>

## Remarks
What is meant by "moments of intertia" varies widely in textbooks and papers. The values returned here are the integrals listed in the Summary section. Some applications may want the values from WorldCoordinatesSecondMoments instead of the values returned here.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_VolumeMassProperties">VolumeMassProperties Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />