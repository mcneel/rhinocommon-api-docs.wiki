# Surface.Extend Method 
 

Extends an untrimmed surface along one edge.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Surface Extend(
	IsoStatus edge,
	double extensionLength,
	bool smooth
)
```

**VB**<br />
``` VB
Public Function Extend ( 
	edge As IsoStatus,
	extensionLength As Double,
	smooth As Boolean
) As Surface
```


#### Parameters
&nbsp;<dl><dt>edge</dt><dd>Type: <a href="T_Rhino_Geometry_IsoStatus">Rhino.Geometry.IsoStatus</a><br />Edge to extend. Must be North, South, East, or West.</dd><dt>extensionLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />distance to extend.</dd><dt>smooth</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true for smooth (C-infinity) extension. false for a C1- ruled extension.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Surface">Surface</a><br />New extended surface on success.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />