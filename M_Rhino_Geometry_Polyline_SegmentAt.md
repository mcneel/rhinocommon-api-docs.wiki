# Polyline.SegmentAt Method 
 

Gets the line segment at the given index.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Line SegmentAt(
	int index
)
```

**VB**<br />
``` VB
Public Function SegmentAt ( 
	index As Integer
) As Line
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of segment to retrieve.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Line">Line</a><br />Line segment at index or Line.Unset on failure.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Polyline">Polyline Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />