# File3dmObjectTable Class
 

Represents a simple object table for a file that is open externally. 
This class mimics Rhino.DocObjects.Tables.ObjectTable while providing external eccess to the file.



## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.FileIO.File3dmObjectTable<br />
**Namespace:**&nbsp;<a href="N_Rhino_FileIO">Rhino.FileIO</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class File3dmObjectTable : IEnumerable<File3dmObject>, 
	IEnumerable
```

**VB**<br />
``` VB
Public Class File3dmObjectTable
	Implements IEnumerable(Of File3dmObject), IEnumerable
```

The File3dmObjectTable type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dmObjectTable_Count">Count</a></td><td>
Gets the number of File3dmObjects in this table.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_FileIO_File3dmObjectTable_Item">Item</a></td><td>
Gets the File3dmObject at the given index. The index must be valid or an IndexOutOfRangeException will be thrown.</td></tr></table>&nbsp;
<a href="#file3dmobjecttable-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddArc">AddArc(Arc)</a></td><td>
Adds a curve object to the document representing an arc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddArc_1">AddArc(Arc, ObjectAttributes)</a></td><td>
Adds a curve object to the document representing an arc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddBrep">AddBrep(Brep)</a></td><td>
Adds a brep object to Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddBrep_1">AddBrep(Brep, ObjectAttributes)</a></td><td>
Adds a brep object to Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddCircle">AddCircle(Circle)</a></td><td>
Adds a curve object to the document representing a circle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddCircle_1">AddCircle(Circle, ObjectAttributes)</a></td><td>
Adds a curve object to the document representing a circle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddClippingPlane">AddClippingPlane(Plane, Double, Double, IEnumerable(Guid))</a></td><td>
Adds a clipping plane object to Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddClippingPlane_2">AddClippingPlane(Plane, Double, Double, Guid)</a></td><td>
Adds a clipping plane object to Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddClippingPlane_1">AddClippingPlane(Plane, Double, Double, IEnumerable(Guid), ObjectAttributes)</a></td><td>
Adds a clipping plane object to Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddCurve">AddCurve(Curve)</a></td><td>
Adds a curve object to the table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddCurve_1">AddCurve(Curve, ObjectAttributes)</a></td><td>
Adds a curve object to the table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddEllipse">AddEllipse(Ellipse)</a></td><td>
Adds a curve object to the document representing an ellipse.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddEllipse_1">AddEllipse(Ellipse, ObjectAttributes)</a></td><td>
Adds a curve object to the document representing an ellipse.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddExtrusion">AddExtrusion(Extrusion)</a></td><td>
Adds an extrusion object to Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddExtrusion_1">AddExtrusion(Extrusion, ObjectAttributes)</a></td><td>
Adds an extrusion object to Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddHatch">AddHatch(Hatch)</a></td><td>
Adds a hatch to the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddHatch_1">AddHatch(Hatch, ObjectAttributes)</a></td><td>
Adds a hatch to the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddLeader_2">AddLeader(IEnumerable(Point3d))</a></td><td>
Adds an annotation leader to the document. This overload is only provided in the Rhino SDK.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddLeader_5">AddLeader(String, IEnumerable(Point3d))</a></td><td>
Adds an annotation leader to the document. This overload is only provided in the Rhino SDK.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddLeader">AddLeader(Plane, IEnumerable(Point2d))</a></td><td>
Adds an annotation leader to the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddLeader_3">AddLeader(String, Plane, IEnumerable(Point2d))</a></td><td>
Adds an annotation leader to the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddLeader_1">AddLeader(Plane, IEnumerable(Point2d), ObjectAttributes)</a></td><td>
Adds an annotation leader to the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddLeader_4">AddLeader(String, Plane, IEnumerable(Point2d), ObjectAttributes)</a></td><td>
Adds an annotation leader to the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddLine">AddLine(Line)</a></td><td>
Adds a line object to Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddLine_1">AddLine(Line, ObjectAttributes)</a></td><td>
Adds a line object to Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddLine_2">AddLine(Point3d, Point3d)</a></td><td>
Adds a line object to Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddLine_3">AddLine(Point3d, Point3d, ObjectAttributes)</a></td><td>
Adds a line object to Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddLinearDimension">AddLinearDimension(LinearDimension)</a></td><td>
Adds a linear dimension to the 3dm file object table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddLinearDimension_1">AddLinearDimension(LinearDimension, ObjectAttributes)</a></td><td>
Adds a linear dimension to the 3dm file object table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddMesh">AddMesh(Mesh)</a></td><td>
Adds a mesh object to Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddMesh_1">AddMesh(Mesh, ObjectAttributes)</a></td><td>
Adds a mesh object to Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddPoint">AddPoint(Point3d)</a></td><td>
Adds a point object to the table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddPoint_2">AddPoint(Point3f)</a></td><td>
Adds a point object to the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddPoint_1">AddPoint(Point3d, ObjectAttributes)</a></td><td>
Adds a point object to the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddPoint_3">AddPoint(Point3f, ObjectAttributes)</a></td><td>
Adds a point object to the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddPoint_4">AddPoint(Double, Double, Double)</a></td><td>
Adds a point object to the table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddPointCloud_2">AddPointCloud(IEnumerable(Point3d))</a></td><td>
Adds a point cloud object to the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddPointCloud">AddPointCloud(PointCloud)</a></td><td>
Adds a point cloud object to the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddPointCloud_3">AddPointCloud(IEnumerable(Point3d), ObjectAttributes)</a></td><td>
Adds a point cloud object to the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddPointCloud_1">AddPointCloud(PointCloud, ObjectAttributes)</a></td><td>
Adds a point cloud object to the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddPoints">AddPoints(IEnumerable(Point3d))</a></td><td>
Adds multiple points to the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddPoints_2">AddPoints(IEnumerable(Point3f))</a></td><td>
Adds multiple points to the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddPoints_1">AddPoints(IEnumerable(Point3d), ObjectAttributes)</a></td><td>
Adds multiple points to the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddPoints_3">AddPoints(IEnumerable(Point3f), ObjectAttributes)</a></td><td>
Adds multiple points to the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddPolyline">AddPolyline(IEnumerable(Point3d))</a></td><td>
Adds a polyline object to Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddPolyline_1">AddPolyline(IEnumerable(Point3d), ObjectAttributes)</a></td><td>
Adds a polyline object to Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddSphere">AddSphere(Sphere)</a></td><td>
Adds a surface object to the document representing a sphere.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddSphere_1">AddSphere(Sphere, ObjectAttributes)</a></td><td>
Adds a surface object to the document representing a sphere.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddSurface">AddSurface(Surface)</a></td><td>
Adds a surface object to Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddSurface_1">AddSurface(Surface, ObjectAttributes)</a></td><td>
Adds a surface object to Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddText">AddText(Text3d)</a></td><td>
Adds an annotation text object to the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddText_1">AddText(Text3d, ObjectAttributes)</a></td><td>
Adds an annotation text object to the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddText_2">AddText(String, Plane, Double, String, Boolean, Boolean)</a></td><td>
Adds an annotation text object to the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddText_3">AddText(String, Plane, Double, String, Boolean, Boolean, ObjectAttributes)</a></td><td>
Adds an annotation text object to the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddText_4">AddText(String, Plane, Double, String, Boolean, Boolean, TextJustification)</a></td><td>
Adds an annotation text object to the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddText_5">AddText(String, Plane, Double, String, Boolean, Boolean, TextJustification, ObjectAttributes)</a></td><td>
Adds an annotation text object to the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddTextDot">AddTextDot(TextDot)</a></td><td>
Adds a text dot object to Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddTextDot_2">AddTextDot(String, Point3d)</a></td><td>
Adds a text dot object to the table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddTextDot_1">AddTextDot(TextDot, ObjectAttributes)</a></td><td>
Adds a text dot object to Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_AddTextDot_3">AddTextDot(String, Point3d, ObjectAttributes)</a></td><td>
Adds a text dot object to the table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_Delete_1">Delete(IEnumerable(Guid))</a></td><td>
Deletes a collection of objects from the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_Delete_2">Delete(Guid)</a></td><td>
Deletes object from document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_Delete">Delete(File3dmObject)</a></td><td>
Deletes object from document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_Dump">Dump</a></td><td>
Prepares a text dump of object table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_FindByLayer">FindByLayer</a></td><td>
Finds all File3dmObject that are in a given layer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_GetBoundingBox">GetBoundingBox</a></td><td>
Gets the bounding box containing every object in this table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_FileIO_File3dmObjectTable_GetEnumerator">GetEnumerator</a></td><td>
Gets the enumerator that visits any <a href="T_Rhino_FileIO_File3dmObject">File3dmObject</a> in this table.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#file3dmobjecttable-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_FileIO">Rhino.FileIO Namespace</a><br />