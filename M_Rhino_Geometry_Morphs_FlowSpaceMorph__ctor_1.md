# FlowSpaceMorph Constructor (Curve, Curve, Boolean, Boolean, Boolean)
 

Constructs a flow space morph.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Morphs">Rhino.Geometry.Morphs</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public FlowSpaceMorph(
	Curve curve0,
	Curve curve1,
	bool reverseCurve0,
	bool reverseCurve1,
	bool preventStretching
)
```

**VB**<br />
``` VB
Public Sub New ( 
	curve0 As Curve,
	curve1 As Curve,
	reverseCurve0 As Boolean,
	reverseCurve1 As Boolean,
	preventStretching As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>curve0</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Base curve.</dd><dt>curve1</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />Target curve.</dd><dt>reverseCurve0</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, then direction of curve0 is reversed.</dd><dt>reverseCurve1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, then direction of curve1 is reversed.</dd><dt>preventStretching</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, the length of the objects along the curve directions are not changed. If false, objects are stretched or compressed in the curve direction so that the relationship to the target curve is the same as it is to the base curve.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Morphs_FlowSpaceMorph">FlowSpaceMorph Class</a><br /><a href="Overload_Rhino_Geometry_Morphs_FlowSpaceMorph__ctor">FlowSpaceMorph Overload</a><br /><a href="N_Rhino_Geometry_Morphs">Rhino.Geometry.Morphs Namespace</a><br />