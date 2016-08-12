# Vector3f.Transform Method 
 

Transforms the vector in place. 
The transformation matrix acts on the left of the vector; i.e.,

result = transformation*vector


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public void Transform(
	Transform transformation
)
```

**VB**<br />
``` VB
Public Sub Transform ( 
	transformation As Transform
)
```


#### Parameters
&nbsp;<dl><dt>transformation</dt><dd>Type: <a href="T_Rhino_Geometry_Transform">Rhino.Geometry.Transform</a><br />Transformation matrix to apply.</dd></dl>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector3f">Vector3f Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />