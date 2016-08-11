# HostUtils.InPlaceConstCast Method 
 

DO NOT USE UNLESS YOU ARE CERTAIN ABOUT THE IMPLICATIONS. 
This is an expert user function which should not be needed in most cases. This function is similar to a const_cast in C++ to allow an object to be made temporarily modifiable without causing RhinoCommon to convert the class from const to non-const by creating a duplicate.

You must call this function with a true parameter, make your modifications, and then restore the const flag by calling this function again with a false parameter. If you have any questions, please contact McNeel developer support before using!


**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static void InPlaceConstCast(
	GeometryBase geometry,
	bool makeNonConst
)
```

**VB**<br />
``` VB
Public Shared Sub InPlaceConstCast ( 
	geometry As GeometryBase,
	makeNonConst As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>geometry</dt><dd>Type: <a href="T_Rhino_Geometry_GeometryBase">Rhino.Geometry.GeometryBase</a><br />Some geometry.</dd><dt>makeNonConst</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />A boolean value.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Runtime_HostUtils">HostUtils Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />