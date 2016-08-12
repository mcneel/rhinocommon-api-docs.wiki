# CurveBlend.HandlePoint Method 
 

Returns the location of a handle point of the blend

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public Point3d HandlePoint(
	int end,
	int index
)
```

**VB**<br />
``` VB
Public Function HandlePoint ( 
	end As Integer,
	index As Integer
) As Point3d
```


#### Parameters
&nbsp;<dl><dt>end</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Get 0: start, 1: end</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Point to get</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_Point3d">Point3d</a><br />Point location

## Version Information


####  
Supported in: 6.0.16224.21491<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_CurveBlend">CurveBlend Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />