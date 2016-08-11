# CustomObjectGrips.NewGeometry Method 
 

If the grips control just one object, then override NewGeometry(). When NewGeometry() is called, return new geometry calculated from the current grip locations. This happens once at the end of a grip drag.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual GeometryBase NewGeometry()
```

**VB**<br />
``` VB
Protected Overridable Function NewGeometry As GeometryBase
```


#### Return Value
Type: <a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a><br />The new geometry. The default implementation returns null.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Custom_CustomObjectGrips">CustomObjectGrips Class</a><br /><a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom Namespace</a><br />