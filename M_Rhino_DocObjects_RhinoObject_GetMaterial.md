# RhinoObject.GetMaterial Method 
 

Gets material that this object uses based on it's attributes and the document that the object is associated with. In the rare case that a document is not associated with this object, null will be returned.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Material GetMaterial(
	bool frontMaterial
)
```

**VB**<br />
``` VB
Public Function GetMaterial ( 
	frontMaterial As Boolean
) As Material
```


#### Parameters
&nbsp;<dl><dt>frontMaterial</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, gets the material used to render the object's front side</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_Material">Material</a><br />\[Missing <returns> documentation for "M:Rhino.DocObjects.RhinoObject.GetMaterial(System.Boolean)"\]

## See Also


#### Reference
<a href="T_Rhino_DocObjects_RhinoObject">RhinoObject Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />