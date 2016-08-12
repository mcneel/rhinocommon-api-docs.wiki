# GeometryBase.IsDocumentControlled Property 
 

If true this object may not be modified. Any properties or functions that attempt to modify this object when it is set to "IsReadOnly" will throw a NotSupportedException.

**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public override sealed bool IsDocumentControlled { get; }
```

**VB**<br />
``` VB
Public Overrides NotOverridable ReadOnly Property IsDocumentControlled As Boolean
	Get
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Geometry_GeometryBase">GeometryBase Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />