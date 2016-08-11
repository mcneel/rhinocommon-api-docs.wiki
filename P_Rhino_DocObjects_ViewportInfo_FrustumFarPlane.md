# ViewportInfo.FrustumFarPlane Property 
 

Gets far clipping plane if camera and frustum are valid. The plane's frame is the same as the camera's frame. The origin is located at the intersection of the camera direction ray and the far clipping plane. The plane's normal points into the frustum towards the camera location.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Plane FrustumFarPlane { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property FrustumFarPlane As Plane
	Get
```


#### Property Value
Type: <a href="T_Rhino_Geometry_Plane">Plane</a>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ViewportInfo">ViewportInfo Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />