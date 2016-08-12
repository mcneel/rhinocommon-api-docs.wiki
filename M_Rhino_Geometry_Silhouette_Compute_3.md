# Silhouette.Compute Method (GeometryBase, SilhouetteType, Point3d, Double, Double, IEnumerable(Plane), CancellationToken)
 

Compute silhouettes of a shape for a perspective projection.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Silhouette[] Compute(
	GeometryBase geometry,
	SilhouetteType silhouetteType,
	Point3d perspectiveCameraLocation,
	double tolerance,
	double angleToleranceRadians,
	IEnumerable<Plane> clippingPlanes,
	CancellationToken cancelToken
)
```

**VB**<br />
``` VB
Public Shared Function Compute ( 
	geometry As GeometryBase,
	silhouetteType As SilhouetteType,
	perspectiveCameraLocation As Point3d,
	tolerance As Double,
	angleToleranceRadians As Double,
	clippingPlanes As IEnumerable(Of Plane),
	cancelToken As CancellationToken
) As Silhouette()
```


#### Parameters
&nbsp;<dl><dt>geometry</dt><dd>Type: <a href="T_Rhino_Geometry_GeometryBase">Rhino.Geometry.GeometryBase</a><br />Geometry whose silhouettes need to be computed. Can be Brep, BrepFace, Mesh, or Extrusion.</dd><dt>silhouetteType</dt><dd>Type: <a href="T_Rhino_Geometry_SilhouetteType">Rhino.Geometry.SilhouetteType</a><br />Types of silhouette to compute.</dd><dt>perspectiveCameraLocation</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />Location of perspective camera.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Tolerance to use for determining projecting relationships. Surfaces and curves that are closer than tolerance, may be treated as projecting. When in doubt use RhinoDoc.ModelAbsoluteTolerance.</dd><dt>angleToleranceRadians</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Angular tolerance to use for determining projecting relationships. A surface normal N that satisfies N o cameraDirection < Sin(angleToleranceRadians) may be considered projecting. When in doubt use RhinoDoc.ModelAngleToleranceRadians.</dd><dt>clippingPlanes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Plane">Plane</a>)<br />Optional collection of clipping planes.</dd><dt>cancelToken</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />Computation cancellation token.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Silhouette">Silhouette</a>[]<br />Array of silhouette curves.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Silhouette">Silhouette Class</a><br /><a href="Overload_Rhino_Geometry_Silhouette_Compute">Compute Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />