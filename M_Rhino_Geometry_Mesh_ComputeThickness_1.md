# Mesh.ComputeThickness Method (IEnumerable(Mesh), Double, Double, CancellationToken)
 

Compute thickness metrics for this mesh.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static MeshThicknessMeasurement[] ComputeThickness(
	IEnumerable<Mesh> meshes,
	double maximumThickness,
	double sharpAngle,
	CancellationToken cancelToken
)
```

**VB**<br />
``` VB
Public Shared Function ComputeThickness ( 
	meshes As IEnumerable(Of Mesh),
	maximumThickness As Double,
	sharpAngle As Double,
	cancelToken As CancellationToken
) As MeshThicknessMeasurement()
```


#### Parameters
&nbsp;<dl><dt>meshes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Mesh">Mesh</a>)<br />Meshes to include in thickness analysis.</dd><dt>maximumThickness</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Maximum thickness to consider. Use as small a thickness as possible to speed up the solver.</dd><dt>sharpAngle</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Sharpness angle in radians.</dd><dt>cancelToken</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />Computation cancellation token.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_MeshThicknessMeasurement">MeshThicknessMeasurement</a>[]<br />Array of thickness measurements.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="Overload_Rhino_Geometry_Mesh_ComputeThickness">ComputeThickness Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />