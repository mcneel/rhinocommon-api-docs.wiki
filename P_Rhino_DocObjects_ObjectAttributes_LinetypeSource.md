# ObjectAttributes.LinetypeSource Property 
 

The Linetype used to display an object is specified in one of two ways. If LinetypeSource is ON::linetype_from_layer, then the object's layer ON_Layer::Linetype() is used. If LinetypeSource is ON::linetype_from_object, then value of m_linetype is used.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public ObjectLinetypeSource LinetypeSource { get; set; }
```

**VB**<br />
``` VB
Public Property LinetypeSource As ObjectLinetypeSource
	Get
	Set
```


#### Property Value
Type: <a href="T_Rhino_DocObjects_ObjectLinetypeSource">ObjectLinetypeSource</a>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ObjectAttributes">ObjectAttributes Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />