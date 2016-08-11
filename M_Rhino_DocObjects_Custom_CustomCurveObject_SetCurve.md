# CustomCurveObject.SetCurve Method 
 

Only for developers who are defining custom subclasses of CurveObject. Directly sets the internal curve geometry for this object. Note that this function does not work with Rhino's "undo".

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected Curve SetCurve(
	Curve curve
)
```

**VB**<br />
``` VB
Protected Function SetCurve ( 
	curve As Curve
) As Curve
```


#### Parameters
&nbsp;<dl><dt>curve</dt><dd>Type: <a href="T_Rhino_Geometry_Curve">Rhino.Geometry.Curve</a><br />\[Missing <param name="curve"/> documentation for "M:Rhino.DocObjects.Custom.CustomCurveObject.SetCurve(Rhino.Geometry.Curve)"\]</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Curve">Curve</a><br />The old curve geometry that was set for this object

## Remarks
Note that this function does not work with Rhino's "undo". The typical approach for adjusting the curve geometry is to modify the object that you get when you call the CurveGeometry property and then call CommitChanges.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Custom_CustomCurveObject">CustomCurveObject Class</a><br /><a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom Namespace</a><br />