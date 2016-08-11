# Interop.FromOnSurface Method 
 

Copies a Rhino_DotNet surface to a RhinoCommon Surface class.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Surface FromOnSurface(
	Object source
)
```

**VB**<br />
``` VB
Public Shared Function FromOnSurface ( 
	source As Object
) As Surface
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Any of the following in the RMA.OpenNURBS namespace are acceptable. IOnSurface, OnSurface, IOnPlaneSurface, OnPlaneSurface, IOnClippingPlaneSurface, OnClippingPlaneSurface, IOnNurbsSurface, OnNurbsSurfac, IOnRevSurface, OnRevSurface, IOnSumSurface, OnSumSurface.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Surface">Surface</a><br />RhinoCommon object on success. This will be an independent copy.

## See Also


#### Reference
<a href="T_Rhino_Runtime_Interop">Interop Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />