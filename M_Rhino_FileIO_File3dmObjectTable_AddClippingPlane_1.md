# File3dmObjectTable.AddClippingPlane Method (Plane, Double, Double, IEnumerable(Guid), ObjectAttributes)
 

Adds a clipping plane object to Rhino.

**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public Guid AddClippingPlane(
	Plane plane,
	double uMagnitude,
	double vMagnitude,
	IEnumerable<Guid> clippedViewportIds,
	ObjectAttributes attributes
)
```

**VB**<br />
``` VB
Public Function AddClippingPlane ( 
	plane As Plane,
	uMagnitude As Double,
	vMagnitude As Double,
	clippedViewportIds As IEnumerable(Of Guid),
	attributes As ObjectAttributes
) As Guid
```


#### Parameters
&nbsp;<dl><dt>plane</dt><dd>Type: <a href="T_Rhino_Geometry_Plane">Rhino.Geometry.Plane</a><br />A plane.</dd><dt>uMagnitude</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The size in U direction.</dd><dt>vMagnitude</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The size in V direction.</dd><dt>clippedViewportIds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>)<br />list of viewport ids that the new clipping plane will clip.</dd><dt>attributes</dt><dd>Type: <a href="T_Rhino_DocObjects_ObjectAttributes">Rhino.DocObjects.ObjectAttributes</a><br />Attributes to apply to point cloud.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />A unique identifier for the object.

## See Also


#### Reference
<a href="T_Rhino_FileIO_File3dmObjectTable">File3dmObjectTable Class</a><br /><a href="Overload_Rhino_FileIO_File3dmObjectTable_AddClippingPlane">AddClippingPlane Overload</a><br /><a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />