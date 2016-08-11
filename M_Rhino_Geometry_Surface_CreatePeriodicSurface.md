# Surface.CreatePeriodicSurface Method 
 

Constructs a periodic surface from a base surface and a direction.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Surface CreatePeriodicSurface(
	Surface baseSurface,
	int direction
)
```

**VB**<br />
``` VB
Public Shared Function CreatePeriodicSurface ( 
	baseSurface As Surface,
	direction As Integer
) As Surface
```


#### Parameters
&nbsp;<dl><dt>baseSurface</dt><dd>Type: <a href="T_Rhino_Geometry_Surface">Rhino.Geometry.Surface</a><br />\[Missing <param name="baseSurface"/> documentation for "M:Rhino.Geometry.Surface.CreatePeriodicSurface(Rhino.Geometry.Surface,System.Int32)"\]</dd><dt>direction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The direction to make periodic, either 0 = U, or 1 = V.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Surface">Surface</a><br />A Surface on success or null on failure.

## See Also


#### Reference
<a href="T_Rhino_Geometry_Surface">Surface Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />