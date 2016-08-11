# InstanceObject.Explode Method 
 

Explodes the instance reference into pieces.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void Explode(
	bool explodeNestedInstances,
	out RhinoObject[] pieces,
	out ObjectAttributes[] pieceAttributes,
	out Transform[] pieceTransforms
)
```

**VB**<br />
``` VB
Public Sub Explode ( 
	explodeNestedInstances As Boolean,
	<OutAttribute> ByRef pieces As RhinoObject(),
	<OutAttribute> ByRef pieceAttributes As ObjectAttributes(),
	<OutAttribute> ByRef pieceTransforms As Transform()
)
```


#### Parameters
&nbsp;<dl><dt>explodeNestedInstances</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true, then nested instance references are recursively exploded into pieces until actual geometry is found. If false, an InstanceObject is added to the pieces out parameter when this InstanceObject has nested references.</dd><dt>pieces</dt><dd>Type: <a href="T_Rhino_DocObjects_RhinoObject">Rhino.DocObjects.RhinoObject</a>[]<br />An array of Rhino objects will be assigned to this out parameter during this call.</dd><dt>pieceAttributes</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjectAttributes">Rhino.DocObjects.ObjectAttributes</a>[]<br />An array of object attributes will be assigned to this out parameter during this call.</dd><dt>pieceTransforms</dt><dd>Type: <a href="T_Rhino_Geometry_Transform">Rhino.Geometry.Transform</a>[]<br />An array of the previously applied transform matrices will be assigned to this out parameter during this call.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_InstanceObject">InstanceObject Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />