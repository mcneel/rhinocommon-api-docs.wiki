# BrepTrimList.AddSingularTrim Method 
 

Add a new singular trim to the brep.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public BrepTrim AddSingularTrim(
	BrepVertex vertex,
	BrepLoop loop,
	IsoStatus iso,
	int curve2dIndex
)
```

**VB**<br />
``` VB
Public Function AddSingularTrim ( 
	vertex As BrepVertex,
	loop As BrepLoop,
	iso As IsoStatus,
	curve2dIndex As Integer
) As BrepTrim
```


#### Parameters
&nbsp;<dl><dt>vertex</dt><dd>Type: <a href="T_Rhino_Geometry_BrepVertex">Rhino.Geometry.BrepVertex</a><br />vertex along collapsed surface edge</dd><dt>loop</dt><dd>Type: <a href="T_Rhino_Geometry_BrepLoop">Rhino.Geometry.BrepLoop</a><br />trim is appended to this loop</dd><dt>iso</dt><dd>Type: <a href="T_Rhino_Geometry_IsoStatus">Rhino.Geometry.IsoStatus</a><br />\[Missing <param name="iso"/> documentation for "M:Rhino.Geometry.Collections.BrepTrimList.AddSingularTrim(Rhino.Geometry.BrepVertex,Rhino.Geometry.BrepLoop,Rhino.Geometry.IsoStatus,System.Int32)"\]</dd><dt>curve2dIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />index of 2d trimming curve</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Geometry_BrepTrim">BrepTrim</a><br />new trim

## See Also


#### Reference
<a href="T_Rhino_Geometry_Collections_BrepTrimList">BrepTrimList Class</a><br /><a href="N_Rhino_Geometry_Collections">Rhino.Geometry.Collections Namespace</a><br />