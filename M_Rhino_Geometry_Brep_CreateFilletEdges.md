# Brep.CreateFilletEdges Method 
 

Fillets, chamfers, or blends the edges of a brep.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Brep[] CreateFilletEdges(
	Brep brep,
	IEnumerable<int> edgeIndices,
	IEnumerable<double> startRadii,
	IEnumerable<double> endRadii,
	BlendType blendType,
	RailType railType,
	double tolerance
)
```

**VB**<br />
``` VB
Public Shared Function CreateFilletEdges ( 
	brep As Brep,
	edgeIndices As IEnumerable(Of Integer),
	startRadii As IEnumerable(Of Double),
	endRadii As IEnumerable(Of Double),
	blendType As BlendType,
	railType As RailType,
	tolerance As Double
) As Brep()
```


#### Parameters
&nbsp;<dl><dt>brep</dt><dd>Type: <a href="T_Rhino_Geometry_Brep">Rhino.Geometry.Brep</a><br />The brep to fillet, chamfer, or blend edges.</dd><dt>edgeIndices</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />An array of one or more edge indices where the fillet, chamfer, or blend will occur.</dd><dt>startRadii</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>)<br />An array of starting fillet, chamfer, or blend radaii, one for each edge index.</dd><dt>endRadii</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>)<br />An array of ending fillet, chamfer, or blend radaii, one for each edge index.</dd><dt>blendType</dt><dd>Type: <a href="T_Rhino_Geometry_BlendType">Rhino.Geometry.BlendType</a><br />The blend type.</dd><dt>railType</dt><dd>Type: <a href="T_Rhino_Geometry_RailType">Rhino.Geometry.RailType</a><br />The rail type.</dd><dt>tolerance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The tolerance to be used to perform calculations.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Brep">Brep</a>[]<br />Array of Breps if successful.

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Brep">Brep Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />