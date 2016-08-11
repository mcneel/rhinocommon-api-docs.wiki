# ArchivableDictionary.Set Method (String, GeometryBase)
 

Sets any class deriving from the <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a> base class.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public bool Set(
	string key,
	GeometryBase val
)
```

**VB**<br />
``` VB
Public Function Set ( 
	key As String,
	val As GeometryBase
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A text key.</dd><dt>val</dt><dd>Type: <a href="T_Rhino_Geometry_GeometryBase">Rhino.Geometry.GeometryBase</a><br />A geometry object for that key. 
Because this class is a reference type and is mutable, changes to this object <b>will propagate</b> to the object inside the dictionary.

It is up to the user to clone this entry when appropriate. You can use <a href="M_Rhino_Geometry_GeometryBase_Duplicate">Duplicate()</a> for this.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:Rhino.Collections.ArchivableDictionary.Set(System.String,Rhino.Geometry.GeometryBase)"\]

## See Also


#### Reference
<a href="T_Rhino_Collections_ArchivableDictionary">ArchivableDictionary Class</a><br /><a href="Overload_Rhino_Collections_ArchivableDictionary_Set">Set Overload</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />