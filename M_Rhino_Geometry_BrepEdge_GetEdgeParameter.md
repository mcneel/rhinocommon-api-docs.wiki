# BrepEdge.GetEdgeParameter Method 
 

Get corresponding edge parameter for given trim at given trim parameter.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool GetEdgeParameter(
	int trimIndex,
	double trimParameter,
	out double edgeParameter
)
```

**VB**<br />
``` VB
Public Function GetEdgeParameter ( 
	trimIndex As Integer,
	trimParameter As Double,
	<OutAttribute> ByRef edgeParameter As Double
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>trimIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="trimIndex"/> documentation for "M:Rhino.Geometry.BrepEdge.GetEdgeParameter(System.Int32,System.Double,System.Double@)"\]</dd><dt>trimParameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />\[Missing <param name="trimParameter"/> documentation for "M:Rhino.Geometry.BrepEdge.GetEdgeParameter(System.Int32,System.Double,System.Double@)"\]</dd><dt>edgeParameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />\[Missing <param name="edgeParameter"/> documentation for "M:Rhino.Geometry.BrepEdge.GetEdgeParameter(System.Int32,System.Double,System.Double@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_BrepEdge">BrepEdge Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />