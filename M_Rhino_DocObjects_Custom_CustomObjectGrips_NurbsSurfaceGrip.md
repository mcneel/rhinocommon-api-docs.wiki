# CustomObjectGrips.NurbsSurfaceGrip Method 
 

If the grips are control points of a NURBS surface, then this gets the index of the grip that controls the (i,j)-th cv.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual GripObject NurbsSurfaceGrip(
	int i,
	int j
)
```

**VB**<br />
``` VB
Protected Overridable Function NurbsSurfaceGrip ( 
	i As Integer,
	j As Integer
) As GripObject
```


#### Parameters
&nbsp;<dl><dt>i</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index in the first dimension.</dd><dt>j</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index in the second dimension.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_GripObject">GripObject</a><br />A grip controling a NURBS surface CV or null.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Custom_CustomObjectGrips">CustomObjectGrips Class</a><br /><a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom Namespace</a><br />