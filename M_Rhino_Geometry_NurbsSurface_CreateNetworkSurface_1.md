# NurbsSurface.CreateNetworkSurface Method (IEnumerable(Curve), Int32, Int32, IEnumerable(Curve), Int32, Int32, Double, Double, Double, Int32)
 

Builds a surface from an ordered network of curves/edges.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static NurbsSurface CreateNetworkSurface(
	IEnumerable<Curve> uCurves,
	int uContinuityStart,
	int uContinuityEnd,
	IEnumerable<Curve> vCurves,
	int vContinuityStart,
	int vContinuityEnd,
	double edgeTolerance,
	double interiorTolerance,
	double angleTolerance,
	out int error
)
```

**VB**<br />
``` VB
Public Shared Function CreateNetworkSurface ( 
	uCurves As IEnumerable(Of Curve),
	uContinuityStart As Integer,
	uContinuityEnd As Integer,
	vCurves As IEnumerable(Of Curve),
	vContinuityStart As Integer,
	vContinuityEnd As Integer,
	edgeTolerance As Double,
	interiorTolerance As Double,
	angleTolerance As Double,
	<OutAttribute> ByRef error As Integer
) As NurbsSurface
```


#### Parameters
&nbsp;<dl><dt>uCurves</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Curve">Curve</a>)<br />An array, a list or any enumerable set of U curves.</dd><dt>uContinuityStart</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />continuity at first U segment, 0 = loose, 1 = pos, 2 = tan, 3 = curvature.</dd><dt>uContinuityEnd</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />continuity at last U segment, 0 = loose, 1 = pos, 2 = tan, 3 = curvature.</dd><dt>vCurves</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Curve">Curve</a>)<br />An array, a list or any enumerable set of V curves.</dd><dt>vContinuityStart</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />continuity at first V segment, 0 = loose, 1 = pos, 2 = tan, 3 = curvature.</dd><dt>vContinuityEnd</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />continuity at last V segment, 0 = loose, 1 = pos, 2 = tan, 3 = curvature.</dd><dt>edgeTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />tolerance to use along network surface edge.</dd><dt>interiorTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />tolerance to use for the interior curves.</dd><dt>angleTolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />angle tolerance to use.</dd><dt>error</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />If the NurbsSurface could not be created, the error value describes where the failure occured. 0 = success, 1 = curve sorter failed, 2 = network initializing failed, 3 = failed to build surface, 4 = network surface is not valid.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_NurbsSurface">NurbsSurface</a><br />A NurbsSurface or null on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_NurbsSurface">NurbsSurface Class</a><br /><a href="Overload_Rhino_Geometry_NurbsSurface_CreateNetworkSurface">CreateNetworkSurface Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />