# RhinoObject.OnDeleteFromDocument Method 
 

This call informs an object it is about to be deleted. Some objects, like clipping planes, need to do a little extra cleanup before they are deleted.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual void OnDeleteFromDocument(
	RhinoDoc doc
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnDeleteFromDocument ( 
	doc As RhinoDoc
)
```


#### Parameters
&nbsp;<dl><dt>doc</dt><dd>Type: <a href="T_Rhino_RhinoDoc">Rhino.RhinoDoc</a><br />\[Missing <param name="doc"/> documentation for "M:Rhino.DocObjects.RhinoObject.OnDeleteFromDocument(Rhino.RhinoDoc)"\]</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_RhinoObject">RhinoObject Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />