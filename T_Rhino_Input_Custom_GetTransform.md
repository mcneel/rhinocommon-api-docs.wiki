# GetTransform Class
 

\[Missing <summary> documentation for "T:Rhino.Input.Custom.GetTransform"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Rhino_Input_Custom_GetBaseClass">Rhino.Input.Custom.GetBaseClass</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_Input_Custom_GetPoint">Rhino.Input.Custom.GetPoint</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Rhino.Input.Custom.GetTransform<br />
**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public abstract class GetTransform : GetPoint
```

**VB**<br />
``` VB
Public MustInherit Class GetTransform
	Inherits GetPoint
```

The GetTransform type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Input_Custom_GetTransform__ctor">GetTransform</a></td><td>
Initializes a new instance of the GetTransform class</td></tr></table>&nbsp;
<a href="#gettransform-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Input_Custom_GetPoint_DynamicDrawColor">DynamicDrawColor</a></td><td>
Color used by CRhinoGetPoint::DynamicDraw to draw the current point and the line from the base point to the current point.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Input_Custom_GetPoint_FullFrameRedrawDuringGet">FullFrameRedrawDuringGet</a></td><td>
In the "RARE" case that you need to draw some depth buffered geometry during a Get() operation, setting this value to true will force entire frames to be redrawn while the user moves the mouse. This allows DisplayPipeline events to be triggered as well as OnPostDrawObjects NOTE!! Setting this value to true comes with a significant performance penalty because the scene needs to be fully regenerated every frame where the standard DynamicDraw event draws temporary decorations (geometry) on top of a static scene.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Input_Custom_GetTransform_HaveTransform">HaveTransform</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Input_Custom_GetTransform_ObjectList">ObjectList</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Input_Custom_GetPoint_Tag">Tag</a></td><td>
Gets or sets an arbitrary object that can be attached to this <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a> instance. Useful for passing some/ information that you may need in a DynamicDraw event since you can get at this Tag from the GetPointDrawEventArgs.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Input_Custom_GetTransform_Transform">Transform</a></td><td /></tr></table>&nbsp;
<a href="#gettransform-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AcceptColor">AcceptColor</a></td><td>
If you want to allow the user to be able to type in a color r,g,b or name during GetPoint.Get(), GetObject::GetObjects(), etc., then call AcceptColor(true) before calling GetPoint()/GetObject(). If the user chooses to type in a color, then the result code GetResult.Color is returned and you can use RhinoGet.Color() to get the value of the color. If the get accepts points, then the user will not be able to type in r,g,b colors but will be able to type color names.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AcceptCustomMessage">AcceptCustomMessage</a></td><td> (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AcceptNothing">AcceptNothing</a></td><td>
If you want to allow the user to be able to press enter in order to skip selecting a something in GetPoint.Get(), GetObject::GetObjects(), etc., then call AcceptNothing( true ) beforehand.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AcceptNumber">AcceptNumber</a></td><td>
If you want to allow the user to be able to type in a number during GetPoint.Get(), GetObject::GetObjects(), etc., then call AcceptNumber() beforehand. If the user chooses to type in a number, then the result code GetResult.Number is returned and you can use RhinoGet.Number() to get the value of the number. If you are using GetPoint and you want "0" to return (0,0,0) instead of the number zero, then set acceptZero = false.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AcceptPoint">AcceptPoint</a></td><td>
If you want to allow the user to be able to type in a point then call AcceptPoint(true) before calling GetPoint()/GetObject(). If the user chooses to type in a number, then the result code GetResult.Point is returned and you can use RhinoGet.Point() to get the value of the point.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AcceptString">AcceptString</a></td><td>
If you want to allow the user to be able to type in a string during GetPoint.Get(), GetObject::GetObjects(), etc., then call AcceptString(true) before calling GetPoint()/GetObject(). If the user chooses to type in a string, then the result code GetResult.String is returned and you can use RhinoGet.String() to get the value of the string.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AcceptUndo">AcceptUndo</a></td><td>
If you want to allow the user to have an 'undo' option in GetPoint.Get(), GetObject.GetObjects(), etc., then call AcceptUndo(true) beforehand.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_AddConstructionPoint">AddConstructionPoint</a></td><td>
Adds a point to the list of construction points.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_AddConstructionPoints">AddConstructionPoints</a></td><td>
Adds points to the list of construction points.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AddOption_2">AddOption(String)</a></td><td>
Adds a command line option.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AddOption">AddOption(LocalizeStringPair)</a></td><td>
Adds a command line option.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AddOption_3">AddOption(String, String)</a></td><td>
Adds a command line option.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AddOption_1">AddOption(LocalizeStringPair, LocalizeStringPair)</a></td><td>
Adds a command line option.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionColor_2">AddOptionColor(String, OptionColor)</a></td><td>
Add a command line option to get colors and automatically save the value.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionColor">AddOptionColor(LocalizeStringPair, OptionColor)</a></td><td>
Add a command line option to get colors and automatically save the value.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionColor_3">AddOptionColor(String, OptionColor, String)</a></td><td>
Add a command line option to get colors and automatically save the value.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionColor_1">AddOptionColor(LocalizeStringPair, OptionColor, String)</a></td><td>
Add a command line option to get colors and automatically save the value.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionDouble_2">AddOptionDouble(String, OptionDouble)</a></td><td>
Adds a command line option to get numbers and automatically save the value.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionDouble">AddOptionDouble(LocalizeStringPair, OptionDouble)</a></td><td>
Adds a command line option to get numbers and automatically save the value.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionDouble_3">AddOptionDouble(String, OptionDouble, String)</a></td><td>
Adds a command line option to get numbers and automatically save the value.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionDouble_1">AddOptionDouble(LocalizeStringPair, OptionDouble, String)</a></td><td>
Adds a command line option to get numbers and automatically saves the value.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionEnumList__1">AddOptionEnumList(T)</a></td><td>
Adds a choice of enum values as list option
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionEnumSelectionList__1">AddOptionEnumSelectionList(T)</a></td><td>
Adds a list of enum values as option list. Use enumSelection[go.Option.CurrentListOptionIndex] to retrieve selection.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionInteger_2">AddOptionInteger(String, OptionInteger)</a></td><td>
Adds a command line option to get integers and automatically save the value.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionInteger">AddOptionInteger(LocalizeStringPair, OptionInteger)</a></td><td>
Adds a command line option to get integers and automatically save the value.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionInteger_3">AddOptionInteger(String, OptionInteger, String)</a></td><td>
Adds a command line option to get integers and automatically save the value.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionInteger_1">AddOptionInteger(LocalizeStringPair, OptionInteger, String)</a></td><td>
Adds a command line option to get integers and automatically save the value.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionList_1">AddOptionList(String, IEnumerable(String), Int32)</a></td><td>
Adds a command line list option.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionList">AddOptionList(LocalizeStringPair, IEnumerable(LocalizeStringPair), Int32)</a></td><td>
Adds a command line list option.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionToggle_1">AddOptionToggle(String, OptionToggle)</a></td><td>
Adds a command line option to toggle a setting.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionToggle">AddOptionToggle(LocalizeStringPair, OptionToggle)</a></td><td>
Adds a command line option to toggle a setting.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_AddSnapPoint">AddSnapPoint</a></td><td>
Adds a point to the list of osnap points.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_AddSnapPoints">AddSnapPoints</a></td><td>
Adds points to the list of osnap points.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetTransform_AddTransformObjects">AddTransformObjects</a></td><td>
Adds any objects you want transformed and grips you want transformed. Make sure no duplicates are in the list and that no grip ownwers are passed in as objects.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetTransform_CalculateTransform">CalculateTransform</a></td><td>
Retrieves the final transformation. 
Override this virtual function to provide your own custom transformation method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_ClearCommandOptions">ClearCommandOptions</a></td><td>
Clear all command options.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetPoint_ClearConstraints">ClearConstraints</a></td><td>
Removes any explicit constraints added by calls to GetPoint::Constraint() and enable the built-in constraint options.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_ClearConstructionPoints">ClearConstructionPoints</a></td><td>
Remove all construction points.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_ClearDefault">ClearDefault</a></td><td>
Clears any defaults set using SetDefaultPoint, SetDefaultNumber, SetDefaultString, or SetCommandPromptDefault.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_ClearSnapPoints">ClearSnapPoints</a></td><td>
Remove all snap points.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Color">Color</a></td><td>
Gets a color if Get*() returns GetResult.Color.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_CommandResult">CommandResult</a></td><td>
Helper method for getting command result value from getter results.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_Constrain">Constrain(Arc)</a></td><td>
Constrains the picked point to lie on an arc.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_Constrain_2">Constrain(Circle)</a></td><td>
Constrains the picked point to lie on a circle.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_Constrain_4">Constrain(Cylinder)</a></td><td>
Constrains the picked point to lie on a cylinder.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetPoint_Constrain_5">Constrain(Line)</a></td><td>
Constrains the picked point to lie on a line.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_Constrain_9">Constrain(Sphere)</a></td><td>
Constrains the picked point to lie on a sphere.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetPoint_Constrain_3">Constrain(Curve, Boolean)</a></td><td>
Constrains the picked point to lie on a curve.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_Constrain_6">Constrain(Mesh, Boolean)</a></td><td>
Constrains the picked point to lie on a mesh.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_Constrain_7">Constrain(Plane, Boolean)</a></td><td>
constrain the picked point to lie on a plane.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetPoint_Constrain_8">Constrain(Point3d, Point3d)</a></td><td>
Constrains the picked point to lie on a line.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetPoint_Constrain_10">Constrain(Surface, Boolean)</a></td><td>
Constrains the picked point to lie on a surface.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_Constrain_1">Constrain(Brep, Int32, Int32, Boolean)</a></td><td>
Constrains the picked point to lie on a brep.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_ConstrainDistanceFromBasePoint">ConstrainDistanceFromBasePoint</a></td><td>
Sets distance constraint from base point.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetPoint_ConstrainToConstructionPlane">ConstrainToConstructionPlane</a></td><td>
If enabled, the picked point is constrained to be on the active construction plane. If the base point is set, then the point is constrained to be on the plane that contains the base point and is parallel to the active construction plane. By default this constraint is enabled.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_ConstrainToTargetPlane">ConstrainToTargetPlane</a></td><td>
Constrains point to lie on a plane that is parallel to the viewing plane and passes through the view's target point.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_ConstrainToVirtualCPlaneIntersection">ConstrainToVirtualCPlaneIntersection</a></td><td>
If enabled, the picked point is constrained to be on the intersection of the plane and the virtual CPlane going through the plane origin. If the planes are parallel, the constraint works just like planar constraint.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_CustomMessage">CustomMessage</a></td><td> (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Dispose">Dispose()</a></td><td> (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Dispose_1">Dispose(Boolean)</a></td><td> (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetPoint_DrawLineFromPoint">DrawLineFromPoint</a></td><td>
Use DrawLineFromPoint() if you want a dynamic line drawn from a point to the point being picked.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_EnableCurveSnapArrow">EnableCurveSnapArrow</a></td><td>
Controls display of the curve snap arrow icon.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_EnableCurveSnapPerpBar">EnableCurveSnapPerpBar</a></td><td>
Controls display of the curve snap perpendicular bar icon.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_EnableCurveSnapTangentBar">EnableCurveSnapTangentBar</a></td><td>
Controls display of the curve snap tangent bar icon.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_EnableDrawLineFromPoint">EnableDrawLineFromPoint</a></td><td>
Controls drawing of dynamic a line from the start point.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_EnableSnapToCurves">EnableSnapToCurves</a></td><td>
If you want GetPoint() to try to snap to curves when the mouse is near a curve (like the center point in the Circle command when the AroundCurve option is on), then enable the snap to curves option.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_EnableTransparentCommands">EnableTransparentCommands</a></td><td>
Control the availability of transparent commands during the get.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Finalize">Finalize</a></td><td> (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetPoint_Get">Get()</a></td><td>
After setting up options and so on, call GetPoint::Get to get a 3d point. The point is retrieved when the mouse goes down.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_Get_1">Get(Boolean)</a></td><td>
After setting up options and so on, call this method to get a 3d point.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_GetConstructionPoints">GetConstructionPoints</a></td><td>
Gets current construction points.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_GetSelectedEnumValue__1">GetSelectedEnumValue(T)</a></td><td>
Returns the selected enum value. Use this in combination with <a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionEnumList__1">AddOptionEnumList(T)(String, T)</a>. 
This must be called directly after having called a Get method, and having obtained a <a href="T_Rhino_Input_GetResult">Option</a> value.

 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_GetSelectedEnumValueFromSelectionList__1">GetSelectedEnumValueFromSelectionList(T)</a></td><td>
Returns the selected enum value by looking at the list of values from which to select. Use this in combination with <a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionEnumSelectionList__1">AddOptionEnumSelectionList(T)(String, IEnumerable(T), Int32)</a>
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_GetSnapPoints">GetSnapPoints</a></td><td>
Gets current snap points.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetTransform_GetXform">GetXform</a></td><td>
Gets the Transformation. 
Call this after having set up options and so on.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_GotDefault">GotDefault</a></td><td>
Returns true if user pressed Enter to accept a default point, number, or string set using SetDefaultPoint, SetDefaultNumber, or SetDefaultString.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_InterruptMouseMove">InterruptMouseMove</a></td><td>
If you have lengthy computations in OnMouseMove() and/or DymanicDraw() overrides, then periodically call InterruptMouseMove() to see if you should interrupt your work because the mouse has moved again.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Line2d">Line2d</a></td><td>
Returns two points defining the location in the view window of the 2d line selected in GetPoint::Get2dLine(). 
(0,0) = upper left corner of window.

 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Number">Number</a></td><td>
Gets a number if GetPoint.Get(), GetObject.GetObjects(), etc., returns GetResult.Number.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetPoint_OnDynamicDraw">OnDynamicDraw</a></td><td>
Default calls the DynamicDraw event.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_OnMouseDown">OnMouseDown</a></td><td>
Default calls the MouseDown event.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_OnMouseMove">OnMouseMove</a></td><td>
Calls the <a href="E_Rhino_Input_Custom_GetPoint_MouseMove">MouseMove</a> event and can/should be called by overriding implementation.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_OnPostDrawObjects">OnPostDrawObjects</a></td><td>
In the "rare" case that you need to draw some depth buffered geometry during a GetPoint operation, override the OnPostDrawObjects function. NOTE!! Overriding this function comes with a significant performance penalty because the scene needs to be fully regenerated every frame where the standard DynamicDraw event draws temporary decorations (geometry) on top of a static scene.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Option">Option</a></td><td> (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_OptionIndex">OptionIndex</a></td><td> (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_PermitConstraintOptions">PermitConstraintOptions</a></td><td>
Control the availability of the built-in linear, planar, curve, and surface constraint options like "Along", "AlongPerp", "AlongTan", "AlongParallel", "Between", "OnCrv", "OnSrf", ".x", ".y", ".z", ".xy", etc.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_PermitElevatorMode">PermitElevatorMode</a></td><td>
Permits the use of the control key to define a line constraint.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_PermitFromOption">PermitFromOption</a></td><td>
Control the availability of the built-in "From" option. By default, the "From" option is enabled.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_PermitObjectSnap">PermitObjectSnap</a></td><td>
By default, object snaps like "end", "near", etc. are controled by the user. If you want to disable this ability, then call PermitObjectSnap(false).
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_PermitOrthoSnap">PermitOrthoSnap</a></td><td>
Controls availability of ortho snap. Default is true.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_PermitTabMode">PermitTabMode</a></td><td>
Permits the use of the tab key to define a line constraint.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_PickRectangle">PickRectangle</a></td><td>
If the get was a GetObjects() and the mouse was used to select the objects, then the returned rect has left < right and top < bottom. This rect is the Windows GDI screen coordinates of the picking rectangle. RhinoViewport.GetPickXform( pick_rect, pick_xform ) will calculate the picking transformation that was used. In all other cases, left=right=top=bottom=0;
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Point">Point</a></td><td>
Gets a point if Get*() returns GetResult.Point.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Point2d">Point2d</a></td><td>
Returns location in view of point in selected in GetPoint::Get() or GetPoint::Get2dPoint(). (0,0) = upper left corner of window.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetPoint_PointOnCurve">PointOnCurve</a></td><td>
Use to determine is point was on a curve.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_PointOnObject">PointOnObject</a></td><td>
Call this function to see if the point was on an object. If the point was on an object an ObjRef is returned; otherwise null is returned.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Rectangle2d">Rectangle2d</a></td><td>
Returns the location in the view of the 2d rectangle selected in GetPoint::Get2dRectangle(). rect.left < rect.right and rect.top < rect.bottom (0,0) = upper left corner of window.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Result">Result</a></td><td>
Returns result of the Get*() call.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetPoint_SetBasePoint">SetBasePoint</a></td><td>
Sets a base point used by ortho snap, from snap, planar snap, etc.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_SetCommandPrompt">SetCommandPrompt</a></td><td>
Sets prompt message that appears in the command prompt window.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_SetCommandPromptDefault">SetCommandPromptDefault</a></td><td>
Sets message that describes what default value will be used if the user presses enter. This description appears in angle brackets <> in the command prompt window. You do not need to provide a default value description unless you explicity enable AcceptNothing.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_SetDefaultColor">SetDefaultColor</a></td><td>
Sets a color as default value that will be returned if the user presses ENTER key during the get.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_SetDefaultInteger">SetDefaultInteger</a></td><td>
Sets a number as default value that will be returned if the user presses ENTER key during the get.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_SetDefaultNumber">SetDefaultNumber</a></td><td>
Sets a number as default value that will be returned if the user presses ENTER key during the get.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_SetDefaultPoint">SetDefaultPoint</a></td><td>
Sets a point as default value that will be returned if the user presses the ENTER key during the get.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_SetDefaultString">SetDefaultString</a></td><td>
Sets a string as default value that will be returned if the user presses ENTER key during the get.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_SetWaitDuration">SetWaitDuration</a></td><td>
Sets the wait duration (in milliseconds) of the getter. If the duration passes without the user making a decision, the GetResult.Timeout code is returned.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_StringResult">StringResult</a></td><td>
Gets a string if GetPoint.Get(), GetObject.GetObjects(), etc., returns GetResult.String.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetPoint_TryGetBasePoint">TryGetBasePoint</a></td><td> (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Vector">Vector</a></td><td>
Gets a direction if Get*() returns GetResult.Point (Set by some digitizers, but in general it's (0,0,0).
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_View">View</a></td><td>
Gets a view the user clicked in during GetPoint.Get(), GetObject.GetObjects(), etc.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr></table>&nbsp;
<a href="#gettransform-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Rhino_Input_Custom_GetPoint_DynamicDraw">DynamicDraw</a></td><td>
Event to use if you want to dynamically draw things as the mouse/digitizer moves. Every time the mouse moves, DynamicDraw will be called once per viewport. The calls to DynamicDraw happen AFTER the call to MouseMove. If you are drawing anything that takes a long time, periodically call InterruptMouseMove() to see if you should stop.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Rhino_Input_Custom_GetPoint_MouseDown">MouseDown</a></td><td>
Called during Get2dRectangle, Get2dLine, and GetPoint(..,true) when the mouse down event for the initial point occurs. This function is not called during ordinary point getting because the mouse down event terminates an ordinary point get and returns a GetResult.Point result.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Rhino_Input_Custom_GetPoint_MouseMove">MouseMove</a></td><td>
Called every time the mouse moves. MouseMove is called once per mouse move and is called BEFORE any calls to OnDynamicDraw. If you are doing anything that takes a long time, periodically call InterruptMouseMove() to see if you should stop. If the view is such that the 2d screen point can't be mapped to a 3d point, the 'point' argument will be Unset.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_Rhino_Input_Custom_GetPoint_PostDrawObjects">PostDrawObjects</a></td><td>
Same as the DisplayPipeline.PostDrawObjects, but only works during the operation of the Get() function. NOTE: You must set FullFrameRedrawDuringGet to true in order for this event to be called.
 (Inherited from <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a>.)</td></tr></table>&nbsp;
<a href="#gettransform-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />