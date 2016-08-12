# BrepTrimList.Add Method (Int32)
 

Add a new trim that will be part of an inner, outer, or slit loop to the brep.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public BrepTrim Add(
	int curve2dIndex
)
```

**VB**<br />
``` VB
Public Function Add ( 
	curve2dIndex As Integer
) As BrepTrim
```


#### Parameters
&nbsp;<dl><dt>curve2dIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />index of 2d trimming curve</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_BrepTrim">BrepTrim</a><br />New Trim

## Remarks
You should set the trim's tolerance, type, iso, li, and m_ei values. In general, you should try to use the Add( edge, bRev3d, loop, c2i ) version of NewTrim. If you want to add a singular trim, use AddSingularTrim. If you want to add a crvonsrf trim, use AddCurveOnFace. If you want to add a ptonsrf trim, use AddPointOnFace.

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_BrepTrimList">BrepTrimList Class</a><br /><a href="Overload_Rhino_Geometry_Collections_BrepTrimList_Add">Add Overload</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />