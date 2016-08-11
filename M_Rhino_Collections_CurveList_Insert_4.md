# CurveList.Insert Method (Int32, IEnumerable(Point3d))
 

Inserts a polyline at a given index of this list.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void Insert(
	int index,
	IEnumerable<Point3d> polyline
)
```

**VB**<br />
``` VB
Public Sub Insert ( 
	index As Integer,
	polyline As IEnumerable(Of Point3d)
)
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />A 0-based position in the list.</dd><dt>polyline</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Point3d">Point3d</a>)<br />The polyline enumerable from which to construct a copy curve. 
This argument can be null, an array, a list or any enumerable set of <a href="T_Rhino_Geometry_Point3d">Point3d</a>.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Collections_CurveList">CurveList Class</a><br /><a href="Overload_Rhino_Collections_CurveList_Insert">Insert Overload</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />