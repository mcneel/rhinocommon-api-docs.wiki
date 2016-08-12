# Vector3f.Reverse Method 
 

Reverses this vector in place (reverses the direction). 
If this vector contains RhinoMath.UnsetValue, the reverse will also be invalid and false will be returned.


**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public bool Reverse()
```

**VB**<br />
``` VB
Public Function Reverse As Boolean
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true on success or false if the vector is invalid.

## Remarks
Similar to <a href="M_Rhino_Geometry_Vector3f_Negate">Negate</a>, that is only provided for CLR language compliance.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Vector3f">Vector3f Structure</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />