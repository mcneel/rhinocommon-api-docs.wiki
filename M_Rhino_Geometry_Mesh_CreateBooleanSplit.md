# Mesh.CreateBooleanSplit Method 
 

Splits a set of meshes with another set.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public static Mesh[] CreateBooleanSplit(
	IEnumerable<Mesh> meshesToSplit,
	IEnumerable<Mesh> meshSplitters
)
```

**VB**<br />
``` VB
Public Shared Function CreateBooleanSplit ( 
	meshesToSplit As IEnumerable(Of Mesh),
	meshSplitters As IEnumerable(Of Mesh)
) As Mesh()
```


#### Parameters
&nbsp;<dl><dt>meshesToSplit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Mesh">Mesh</a>)<br />A list, an array, or any enumerable set of meshes to be split. If this is null, null will be returned.</dd><dt>meshSplitters</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_Mesh">Mesh</a>)<br />A list, an array, or any enumerable set of meshes that cut. If this is null, null will be returned.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Mesh">Mesh</a>[]<br />A new mesh array, or null on error.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Mesh">Mesh Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />