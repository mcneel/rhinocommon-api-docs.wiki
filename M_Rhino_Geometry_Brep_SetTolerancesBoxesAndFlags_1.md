# Brep.SetTolerancesBoxesAndFlags Method (Boolean, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean)
 

Set tolerances and flags in a Brep.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void SetTolerancesBoxesAndFlags(
	bool bLazy,
	bool bSetVertexTolerances,
	bool bSetEdgeTolerances,
	bool bSetTrimTolerances,
	bool bSetTrimIsoFlags,
	bool bSetTrimTypeFlags,
	bool bSetLoopTypeFlags,
	bool bSetTrimBoxes
)
```

**VB**<br />
``` VB
Public Sub SetTolerancesBoxesAndFlags ( 
	bLazy As Boolean,
	bSetVertexTolerances As Boolean,
	bSetEdgeTolerances As Boolean,
	bSetTrimTolerances As Boolean,
	bSetTrimIsoFlags As Boolean,
	bSetTrimTypeFlags As Boolean,
	bSetLoopTypeFlags As Boolean,
	bSetTrimBoxes As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>bLazy</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, only flags and tolerances that are not set will be calculated.</dd><dt>bSetVertexTolerances</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Set true to compute BrepVertex tolerances.</dd><dt>bSetEdgeTolerances</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Set true to compute BrepEdge tolerances.</dd><dt>bSetTrimTolerances</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Set true to compute BrepTrim tolerances.</dd><dt>bSetTrimIsoFlags</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Set true to compute BrepTrim.IsoStatus values.</dd><dt>bSetTrimTypeFlags</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Set true to compute BrepTrim.TrimType values.</dd><dt>bSetLoopTypeFlags</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Set true to compute BrepLoop.BrepLoopType values.</dd><dt>bSetTrimBoxes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Set true to compute BrepTrim bounding boxes.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="Overload_Rhino_Geometry_Brep_SetTolerancesBoxesAndFlags">SetTolerancesBoxesAndFlags Overload</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />