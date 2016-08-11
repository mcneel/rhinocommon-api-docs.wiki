# InstanceDefinitionTable.Add Method (String, String, Point3d, IEnumerable(GeometryBase))
 

Adds an instance definition to the instance definition table.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int Add(
	string name,
	string description,
	Point3d basePoint,
	IEnumerable<GeometryBase> geometry
)
```

**VB**<br />
``` VB
Public Function Add ( 
	name As String,
	description As String,
	basePoint As Point3d,
	geometry As IEnumerable(Of GeometryBase)
) As Integer
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The definition name.</dd><dt>description</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The definition description.</dd><dt>basePoint</dt><dd>Type: <a href="T_Rhino_Geometry_Point3d">Rhino.Geometry.Point3d</a><br />A base point.</dd><dt>geometry</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Rhino_Geometry_GeometryBase">GeometryBase</a>)<br />An array, a list or any enumerable set of geometry.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />>=0 index of instance definition in the instance definition table. -1 on failure.

## Examples

**C#**<br />
``` C#
using System;

using Rhino;
using Rhino.Geometry;

partial class Examples
{
  public static Rhino.Commands.Result AddNestedBlock(RhinoDoc doc)
  {
    var circle = new Circle(Point3d.Origin, 5);
    Curve[] curveList = { new ArcCurve(circle) };
    var circleIndex = doc.InstanceDefinitions.Add("Circle", "Circle with radius of 5", Point3d.Origin, curveList);
    var transform = Transform.Identity;
    var irefId = doc.InstanceDefinitions[circleIndex].Id;
    var iref = new InstanceReferenceGeometry(irefId, transform);
    circle.Radius = circle.Radius * 2.0;
    GeometryBase[] blockList = { iref, new ArcCurve(circle) };
    var circle2Index = doc.InstanceDefinitions.Add("TwoCircles", "Nested block test", Point3d.Origin, blockList);
    doc.Objects.AddInstanceObject(circle2Index, transform);
    doc.Views.Redraw();
    return Rhino.Commands.Result.Success;
  }
}
```


## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_InstanceDefinitionTable">InstanceDefinitionTable Class</a><br /><a href="Overload_Rhino_DocObjects_Tables_InstanceDefinitionTable_Add">Add Overload</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />