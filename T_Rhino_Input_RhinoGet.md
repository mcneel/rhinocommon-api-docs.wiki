# RhinoGet Class
 

Base class for GetObject, GetPoint, GetSphere, etc. You will never directly create a RhinoGet but you will use its member functions after calling GetObject::GetObjects(), GetPoint::GetPoint(), and so on. Provides tools to set command prompt, set command options, and specify if the "get" can optionally accept numbers, nothing (pressing enter), and undo.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Input.RhinoGet<br />
**Namespace:**&nbsp;<a href="N_Rhino_Input">Rhino.Input</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static class RhinoGet
```

**VB**<br />
``` VB
Public NotInheritable Class RhinoGet
```

The RhinoGet type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Input_RhinoGet_Get2dRectangle">Get2dRectangle</a></td><td>
Gets a rectangle in view window coordinates.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Input_RhinoGet_GetAngle">GetAngle</a></td><td>
Allows user to interactively pick an angle</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Input_RhinoGet_GetArc">GetArc</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Input_RhinoGet_GetBool">GetBool</a></td><td>
Easy to use bool getter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Input_RhinoGet_GetBox">GetBox(Box)</a></td><td>
Asks the user to select a Box in the viewport.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Input_RhinoGet_GetBox_1">GetBox(Box, GetBoxMode, Point3d, String, String, String)</a></td><td>
Asks the user to select a Box in the viewport.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Input_RhinoGet_GetCircle">GetCircle</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Input_RhinoGet_GetColor">GetColor</a></td><td>
Easy to use color getter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_RhinoGet_GetFileName">GetFileName</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Input_RhinoGet_GetFileNameScripted">GetFileNameScripted</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Input_RhinoGet_GetGrip">GetGrip</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Input_RhinoGet_GetGrips">GetGrips</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Input_RhinoGet_GetHelix">GetHelix</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Input_RhinoGet_GetInteger">GetInteger(String, Boolean, Int32)</a></td><td>
Easy to use number getter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Input_RhinoGet_GetInteger_1">GetInteger(String, Boolean, Int32, Int32, Int32)</a></td><td>
Easy to use number getter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Input_RhinoGet_GetLine">GetLine</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_RhinoGet_GetLinearDimension">GetLinearDimension</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_RhinoGet_GetMultipleObjects">GetMultipleObjects(String, Boolean, ObjectType, ObjRef[])</a></td><td>
Easy to use object getter for getting multiple objects.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Input_RhinoGet_GetMultipleObjects_1">GetMultipleObjects(String, Boolean, GetObjectGeometryFilter, ObjRef[])</a></td><td>
Easy to use object getter for getting multiple objects.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_RhinoGet_GetNumber">GetNumber(String, Boolean, Double)</a></td><td>
Easy to use number getter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_RhinoGet_GetNumber_1">GetNumber(String, Boolean, Double, Double, Double)</a></td><td>
Easy to use number getter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_RhinoGet_GetOneObject">GetOneObject(String, Boolean, ObjectType, ObjRef)</a></td><td>
Easy to use object getter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Input_RhinoGet_GetOneObject_1">GetOneObject(String, Boolean, GetObjectGeometryFilter, ObjRef)</a></td><td>
Easy to use object getter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_RhinoGet_GetPlane">GetPlane</a></td><td>
Gets an oriented infinite plane.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_RhinoGet_GetPoint">GetPoint</a></td><td>
Gets a point coordinate from the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Input_RhinoGet_GetPointOnMesh_1">GetPointOnMesh(Guid, String, Boolean, Point3d)</a></td><td>
Gets a point constrained to an existing mesh in the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Input_RhinoGet_GetPointOnMesh">GetPointOnMesh(MeshObject, String, Boolean, Point3d)</a></td><td>
Gets a point constrained to an existing mesh in the document.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Input_RhinoGet_GetPolyline">GetPolyline</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_RhinoGet_GetRectangle">GetRectangle(Point3d[])</a></td><td>
Gets a 3d rectangle.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Input_RhinoGet_GetRectangle_1">GetRectangle(GetBoxMode, Point3d, IEnumerable(String), Point3d[])</a></td><td>
Gets a 3d rectangle made up of four points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Input_RhinoGet_GetSpiral">GetSpiral</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_RhinoGet_GetString">GetString</a></td><td>
Easy to use string getter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_RhinoGet_GetView">GetView</a></td><td>
Allows the user to interactively pick a viewport.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Input_RhinoGet_InGet">InGet</a></td><td>
Returns true if the document is current in a "Get" operation.</td></tr></table>&nbsp;
<a href="#rhinoget-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Input">Rhino.Input Namespace</a><br />