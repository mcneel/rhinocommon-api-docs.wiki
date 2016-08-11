# ObjectTable.FindClippingPlanesForViewport Method 
 

Finds all of the clipping plane objects that actively clip a viewport.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public ClippingPlaneObject[] FindClippingPlanesForViewport(
	RhinoViewport viewport
)
```

**VB**<br />
``` VB
Public Function FindClippingPlanesForViewport ( 
	viewport As RhinoViewport
) As ClippingPlaneObject()
```


#### Parameters
&nbsp;<dl><dt>viewport</dt><dd>Type: <a href="T_Rhino_Display_RhinoViewport">Rhino.Display.RhinoViewport</a><br />The viewport in which clipping planes are searched.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_ClippingPlaneObject">ClippingPlaneObject</a>[]<br />An array of clipping plane objects. The array can be emptry but not null.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_ObjectTable">ObjectTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />