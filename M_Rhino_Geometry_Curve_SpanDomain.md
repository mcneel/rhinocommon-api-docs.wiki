# Curve.SpanDomain Method 
 

Get the domain of the curve span with the given index. Use the SpanCount property to test how many spans there are.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Interval SpanDomain(
	int spanIndex
)
```

**VB**<br />
``` VB
Public Function SpanDomain ( 
	spanIndex As Integer
) As Interval
```


#### Parameters
&nbsp;<dl><dt>spanIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of span.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Interval">Interval</a><br />Interval of the span with the given index.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Curve">Curve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />