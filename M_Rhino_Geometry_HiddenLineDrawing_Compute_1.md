# HiddenLineDrawing.Compute Method (HiddenLineDrawingParameters, Boolean, IProgress(Double), CancellationToken)
 

Perform the hidden line drawing calculation based on input parameters

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static HiddenLineDrawing Compute(
	HiddenLineDrawingParameters parameters,
	bool multipleThreads,
	IProgress<double> progress,
	CancellationToken cancelToken
)
```

**VB**<br />
``` VB
Public Shared Function Compute ( 
	parameters As HiddenLineDrawingParameters,
	multipleThreads As Boolean,
	progress As IProgress(Of Double),
	cancelToken As CancellationToken
) As HiddenLineDrawing
```


#### Parameters
&nbsp;<dl><dt>parameters</dt><dd>Type: <a href="T_Rhino_Geometry_HiddenLineDrawingParameters">Rhino.Geometry.HiddenLineDrawingParameters</a><br />\[Missing <param name="parameters"/> documentation for "M:Rhino.Geometry.HiddenLineDrawing.Compute(Rhino.Geometry.HiddenLineDrawingParameters,System.Boolean,System.IProgress{System.Double},System.Threading.CancellationToken)"\]</dd><dt>multipleThreads</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="multipleThreads"/> documentation for "M:Rhino.Geometry.HiddenLineDrawing.Compute(Rhino.Geometry.HiddenLineDrawingParameters,System.Boolean,System.IProgress{System.Double},System.Threading.CancellationToken)"\]</dd><dt>progress</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/hh138298" target="_blank">System.IProgress</a>(<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>)<br />\[Missing <param name="progress"/> documentation for "M:Rhino.Geometry.HiddenLineDrawing.Compute(Rhino.Geometry.HiddenLineDrawingParameters,System.Boolean,System.IProgress{System.Double},System.Threading.CancellationToken)"\]</dd><dt>cancelToken</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />\[Missing <param name="cancelToken"/> documentation for "M:Rhino.Geometry.HiddenLineDrawing.Compute(Rhino.Geometry.HiddenLineDrawingParameters,System.Boolean,System.IProgress{System.Double},System.Threading.CancellationToken)"\]</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_HiddenLineDrawing">HiddenLineDrawing</a><br />Results of calculation on success, null on failure or cancellation

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_HiddenLineDrawing">HiddenLineDrawing Class</a><br /><a href="Overload_Rhino_Geometry_HiddenLineDrawing_Compute">Compute Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />