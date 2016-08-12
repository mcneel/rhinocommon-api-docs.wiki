# Curve.MakeEndsMeet Method 
 

Makes adjustments to the ends of one or both input curves so that they meet at a point.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static bool MakeEndsMeet(
	Curve curveA,
	bool adjustStartCurveA,
	Curve curveB,
	bool adjustStartCurveB
)
```

**VB**<br />
``` VB
Public Shared Function MakeEndsMeet ( 
	curveA As Curve,
	adjustStartCurveA As Boolean,
	curveB As Curve,
	adjustStartCurveB As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>curveA</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />1st curve to adjust.</dd><dt>adjustStartCurveA</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Which end of the 1st curve to adjust: true is start, false is end.</dd><dt>curveB</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />2nd curve to adjust.</dd><dt>adjustStartCurveB</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />which end of the 2nd curve to adjust true==start, false==end.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />