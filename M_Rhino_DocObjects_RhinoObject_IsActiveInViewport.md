# RhinoObject.IsActiveInViewport Method 
 

Determine if this object is active in a particular viewport.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public virtual bool IsActiveInViewport(
	RhinoViewport viewport
)
```

**VB**<br />
``` VB
Public Overridable Function IsActiveInViewport ( 
	viewport As RhinoViewport
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>viewport</dt><dd>Type: <a href="T_Rhino_Display_RhinoViewport">Rhino.Display.RhinoViewport</a><br />\[Missing <param name="viewport"/> documentation for "M:Rhino.DocObjects.RhinoObject.IsActiveInViewport(Rhino.Display.RhinoViewport)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if the object is active in viewport

## Remarks
The default implementation tests for space and viewport id. This handles things like testing if a page space object is visible in a modeling view.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_RhinoObject">RhinoObject Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />