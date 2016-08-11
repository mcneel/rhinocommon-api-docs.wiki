# GumballObject.SetFromBoundingBox Method (Plane, BoundingBox)
 

Sets the gumball bounding box with respect to a frame.

**Namespace:**&nbsp;<a href="N_Rhino_UI_Gumball">Rhino.UI.Gumball</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool SetFromBoundingBox(
	Plane frame,
	BoundingBox frameBoundingBox
)
```

**VB**<br />
``` VB
Public Function SetFromBoundingBox ( 
	frame As Plane,
	frameBoundingBox As BoundingBox
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>frame</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />The frame.</dd><dt>frameBoundingBox</dt><dd>Type: <a href="T_Rhino_Geometry_BoundingBox">Rhino.Geometry.BoundingBox</a><br />Bounding box with respect to frame.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if input is valid and gumball is set. false if input is not valid. In this case, gumball is set to the default.

## See Also


#### Reference
<a href="T_Rhino_UI_Gumball_GumballObject">GumballObject Class</a><br /><a href="Overload_Rhino_UI_Gumball_GumballObject_SetFromBoundingBox">SetFromBoundingBox Overload</a><br /><a href="N_Rhino_UI_Gumball">Rhino.UI.Gumball Namespace</a><br />