# Mesh.Reduce Method (Int32, Boolean, Int32, Boolean, CancellationToken, IProgress(Double), String)
 

Reduce polygon count

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool Reduce(
	int desiredPolygonCount,
	bool allowDistortion,
	int accuracy,
	bool normalizeSize,
	CancellationToken cancelToken,
	IProgress<double> progress,
	out string problemDescription
)
```

**VB**<br />
``` VB
Public Function Reduce ( 
	desiredPolygonCount As Integer,
	allowDistortion As Boolean,
	accuracy As Integer,
	normalizeSize As Boolean,
	cancelToken As CancellationToken,
	progress As IProgress(Of Double),
	<OutAttribute> ByRef problemDescription As String
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>desiredPolygonCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />desired or target number of faces</dd><dt>allowDistortion</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true mesh appearance is not changed even if the target polygon count is not reached</dd><dt>accuracy</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Integer from 1 to 10 telling how accurate reduction algorithm to use. Greater number gives more accurate results</dd><dt>normalizeSize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true mesh is fitted to an axis aligned unit cube until reduction is complete</dd><dt>cancelToken</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />\[Missing <param name="cancelToken"/> documentation for "M:Rhino.Geometry.Mesh.Reduce(System.Int32,System.Boolean,System.Int32,System.Boolean,System.Threading.CancellationToken,System.IProgress{System.Double},System.String@)"\]</dd><dt>progress</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/hh138298" target="_blank">System.IProgress</a>(<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>)<br />\[Missing <param name="progress"/> documentation for "M:Rhino.Geometry.Mesh.Reduce(System.Int32,System.Boolean,System.Int32,System.Boolean,System.Threading.CancellationToken,System.IProgress{System.Double},System.String@)"\]</dd><dt>problemDescription</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="problemDescription"/> documentation for "M:Rhino.Geometry.Mesh.Reduce(System.Int32,System.Boolean,System.Int32,System.Boolean,System.Threading.CancellationToken,System.IProgress{System.Double},System.String@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if mesh is successfully reduced and false if mesh could not be reduced for some reason.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="Overload_Rhino_Geometry_Mesh_Reduce">Reduce Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />