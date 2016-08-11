# GetObject Class
 

The GetObject class is the tool commands use to interactively select objects.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Rhino_Input_Custom_GetBaseClass">Rhino.Input.Custom.GetBaseClass</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Rhino.Input.Custom.GetObject<br />
**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class GetObject : GetBaseClass
```

**VB**<br />
``` VB
Public Class GetObject
	Inherits GetBaseClass
```

The GetObject type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetObject__ctor">GetObject</a></td><td>
Initializes a new instance of the GetObject class</td></tr></table>&nbsp;
<a href="#getobject-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Input_Custom_GetObject_AlreadySelectedObjectSelect">AlreadySelectedObjectSelect</a></td><td>
Allow selecting objects that are already selected. By default, GetObjects() disallows selection of objects that are already selected to avoid putting the same object in the selection set more than once. Calling EnableAlreadySelectedObjectSelect = true overrides that restriction and allows selected objects to be selected and returned by GetObjects. This is useful because, coupled with the return immediately mode of GetObjects(1, -1), it is possible to select a selected object to deselect when the selected objects are being managed outside GetObjects() as in the case of CRhinoPolyEdge::GetEdge().</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Input_Custom_GetObject_BottomObjectPreference">BottomObjectPreference</a></td><td>
By default, if a call to Input is permitted to select different parts of the same object, like a polysurface, a surface and an edge, then the top-most object is prefered. (polysurface beats face beats edge). If you want the bottom most object to be prefered, then call EnableBottomObjectPreference = true before calling GetObjects().</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Input_Custom_GetObject_ChooseOneQuestion">ChooseOneQuestion</a></td><td>
By default, if a call to Input is permitted to select different parts of the same object, like a polysurface and an edge of that polysurface, then the top-most object is automatically selected. If you want the choose-one-object mechanism to include pop up in these cases, then call EnableChooseOneQuestion = true before calling GetObjects().</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Input_Custom_GetObject_DeselectAllBeforePostSelect">DeselectAllBeforePostSelect</a></td><td>
true if pre-selected input will be deselected before post-selection begins when no pre-selected input is valid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Input_Custom_GetObject_GeometryAttributeFilter">GeometryAttributeFilter</a></td><td>
The geometry attribute filter provides a secondary filter that can be used to restrict which objects can be selected. Control of the type of geometry (points, curves, surfaces, meshes, etc.) is provided by GetObject.SetGeometryFilter. The geometry attribute filter is used to require the selected geometry to have certain attributes (open, closed, etc.). The default attribute filter permits selection of all types of geometry.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Input_Custom_GetObject_GeometryFilter">GeometryFilter</a></td><td>
The geometry type filter controls which types of geometry (points, curves, surfaces, meshes, etc.) can be selected. The default geometry type filter permits selection of all types of geometry. NOTE: the filter can be a bitwise combination of multiple ObjectTypes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Input_Custom_GetObject_GroupSelect">GroupSelect</a></td><td>
By default, groups are ignored in GetObject. If you want your call to GetObjects() to select every object in a group that has any objects selected, then enable group selection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Input_Custom_GetObject_InactiveDetailPickEnabled">InactiveDetailPickEnabled</a></td><td>
By default, objects in inactive details are not permitted to be picked. In a few rare cases this is used (ex. picking circles during DimRadius)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Input_Custom_GetObject_ObjectCount">ObjectCount</a></td><td>
Gets the number of objects that were selected.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Input_Custom_GetObject_ObjectsWerePreselected">ObjectsWerePreselected</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Input_Custom_GetObject_OneByOnePostSelect">OneByOnePostSelect</a></td><td>
In one-by-one post selection, the user is forced to select objects by post picking them one at a time.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Input_Custom_GetObject_ReferenceObjectSelect">ReferenceObjectSelect</a></td><td>
By default, reference objects can be selected. If you do not want to be able to select reference objects, then call EnableReferenceObjectSelect=false.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Input_Custom_GetObject_SerialNumber">SerialNumber</a></td><td>
Each instance of GetObject has a unique runtime serial number that is used to identify object selection events associated with that instance.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Input_Custom_GetObject_SubObjectSelect">SubObjectSelect</a></td><td>
By default, GetObject.Input will permit a user to select sub-objects (like a curve in a b-rep or a curve in a group). If you only want the user to select "top" level objects, then call EnableSubObjectSelect = false.</td></tr></table>&nbsp;
<a href="#getobject-class">Back to Top</a>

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
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_AddOption_2">AddOption(String)</a></td><td>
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
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_ClearCommandOptions">ClearCommandOptions</a></td><td>
Clear all command options.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_ClearDefault">ClearDefault</a></td><td>
Clears any defaults set using SetDefaultPoint, SetDefaultNumber, SetDefaultString, or SetCommandPromptDefault.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Color">Color</a></td><td>
Gets a color if Get*() returns GetResult.Color.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_CommandResult">CommandResult</a></td><td>
Helper method for getting command result value from getter results.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetObject_CustomGeometryFilter">CustomGeometryFilter</a></td><td>
Checks geometry to see if it can be selected. Override to provide fancy filtering.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_CustomMessage">CustomMessage</a></td><td> (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetObject_DisablePreSelect">DisablePreSelect</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Dispose">Dispose()</a></td><td> (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Dispose_1">Dispose(Boolean)</a></td><td> (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetObject_EnableClearObjectsOnEntry">EnableClearObjectsOnEntry</a></td><td>
By default the picked object list is cleared when GetObject.GetObjects() is called. If you are reusing a GetObject class and do not want the existing object list cleared when you call Input, then call EnableClearObjectsOnEntry(false) before calling GetObjects().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetObject_EnableHighlight">EnableHighlight</a></td><td>
By default, any object post-pick selected by GetObjects() is highlighted. If you want to post-pick objects and not have them automatically highlight, then call EnableHighlight = false.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetObject_EnableIgnoreGrips">EnableIgnoreGrips</a></td><td>
By default, post selection will select objects with grips on. If you do not want to be able to post select objects with grips on, then call EnableIgnoreGrips = false. The ability to preselect an object with grips on is determined by the value returned by the virtual RhinoObject.IsSelectableWithGripsOn.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetObject_EnablePostSelect">EnablePostSelect</a></td><td>
Control the availability of post selection in GetObjects.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetObject_EnablePreSelect">EnablePreSelect</a></td><td>
Control the pre selection behavior GetObjects.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetObject_EnablePressEnterWhenDonePrompt">EnablePressEnterWhenDonePrompt</a></td><td>
By default, when GetObject.GetObjects is called with minimumNumber > 0 and maximumNumber = 0, the command prompt automatically includes "Press Enter when done" after the user has selected at least minimumNumber of objects. If you want to prohibit the addition of the "Press Enter when done", then call EnablePressEnterWhenDonePrompt = false;</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetObject_EnableSelPrevious">EnableSelPrevious</a></td><td>
By default, any object selected during a command becomes part of the "previous selection set" and can be reselected by the SelPrev command. If you need to select objects but do not want them to be selected by a subsquent call to SelPrev, then call EnableSelPrev = false.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_EnableTransparentCommands">EnableTransparentCommands</a></td><td>
Control the availability of transparent commands during the get.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetObject_EnableUnselectObjectsOnExit">EnableUnselectObjectsOnExit</a></td><td>
By default any objects in the object list are unselected when GetObject.GetObjects() exits with any return code besides Object. If you want to leave the objects selected when non-object input is returned, then call EnableUnselectObjectsOnExit(false) before calling GetObjects().</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Finalize">Finalize</a></td><td> (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetObject_Get">Get</a></td><td>
Call to select a single object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetObject_GetMultiple">GetMultiple</a></td><td>
Call to select objects.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_GetSelectedEnumValue__1">GetSelectedEnumValue(T)</a></td><td>
Returns the selected enum value. Use this in combination with <a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionEnumList__1">AddOptionEnumList(T)(String, T)</a>. 
This must be called directly after having called a Get method, and having obtained a <a href="T_Rhino_Input_GetResult">Option</a> value.

 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_GetSelectedEnumValueFromSelectionList__1">GetSelectedEnumValueFromSelectionList(T)</a></td><td>
Returns the selected enum value by looking at the list of values from which to select. Use this in combination with <a href="M_Rhino_Input_Custom_GetBaseClass_AddOptionEnumSelectionList__1">AddOptionEnumSelectionList(T)(String, IEnumerable(T), Int32)</a>
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_GotDefault">GotDefault</a></td><td>
Returns true if user pressed Enter to accept a default point, number, or string set using SetDefaultPoint, SetDefaultNumber, or SetDefaultString.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Line2d">Line2d</a></td><td>
Returns two points defining the location in the view window of the 2d line selected in GetPoint::Get2dLine(). 
(0,0) = upper left corner of window.

 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Number">Number</a></td><td>
Gets a number if GetPoint.Get(), GetObject.GetObjects(), etc., returns GetResult.Number.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetObject_Object">Object</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetObject_Objects">Objects</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Option">Option</a></td><td> (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_OptionIndex">OptionIndex</a></td><td> (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetObject_PassesGeometryAttributeFilter">PassesGeometryAttributeFilter</a></td><td>
Checks geometry to see if it passes the basic GeometryAttributeFilter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_PickRectangle">PickRectangle</a></td><td>
If the get was a GetObjects() and the mouse was used to select the objects, then the returned rect has left < right and top < bottom. This rect is the Windows GDI screen coordinates of the picking rectangle. RhinoViewport.GetPickXform( pick_rect, pick_xform ) will calculate the picking transformation that was used. In all other cases, left=right=top=bottom=0;
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Point">Point</a></td><td>
Gets a point if Get*() returns GetResult.Point.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Point2d">Point2d</a></td><td>
Returns location in view of point in selected in GetPoint::Get() or GetPoint::Get2dPoint(). (0,0) = upper left corner of window.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Rectangle2d">Rectangle2d</a></td><td>
Returns the location in the view of the 2d rectangle selected in GetPoint::Get2dRectangle(). rect.left < rect.right and rect.top < rect.bottom (0,0) = upper left corner of window.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Result">Result</a></td><td>
Returns result of the Get*() call.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_SetCommandPrompt">SetCommandPrompt</a></td><td>
Sets prompt message that appears in the command prompt window.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_SetCommandPromptDefault">SetCommandPromptDefault</a></td><td>
Sets message that describes what default value will be used if the user presses enter. This description appears in angle brackets <> in the command prompt window. You do not need to provide a default value description unless you explicity enable AcceptNothing.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetObject_SetCustomGeometryFilter">SetCustomGeometryFilter</a></td><td>
Set filter callback function that will be called by the CustomGeometryFilter</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_SetDefaultColor">SetDefaultColor</a></td><td>
Sets a color as default value that will be returned if the user presses ENTER key during the get.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_SetDefaultInteger">SetDefaultInteger</a></td><td>
Sets a number as default value that will be returned if the user presses ENTER key during the get.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_SetDefaultNumber">SetDefaultNumber</a></td><td>
Sets a number as default value that will be returned if the user presses ENTER key during the get.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_SetDefaultPoint">SetDefaultPoint</a></td><td>
Sets a point as default value that will be returned if the user presses the ENTER key during the get.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_SetDefaultString">SetDefaultString</a></td><td>
Sets a string as default value that will be returned if the user presses ENTER key during the get.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetObject_SetPressEnterWhenDonePrompt">SetPressEnterWhenDonePrompt</a></td><td>
The default prompt when EnablePressEnterWhenDonePrompt is enabled is "Press Enter when done". Use this function to specify a different string to be appended.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_SetWaitDuration">SetWaitDuration</a></td><td>
Sets the wait duration (in milliseconds) of the getter. If the duration passes without the user making a decision, the GetResult.Timeout code is returned.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_StringResult">StringResult</a></td><td>
Gets a string if GetPoint.Get(), GetObject.GetObjects(), etc., returns GetResult.String.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_Vector">Vector</a></td><td>
Gets a direction if Get*() returns GetResult.Point (Set by some digitizers, but in general it's (0,0,0).
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_Input_Custom_GetBaseClass_View">View</a></td><td>
Gets a view the user clicked in during GetPoint.Get(), GetObject.GetObjects(), etc.
 (Inherited from <a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass</a>.)</td></tr></table>&nbsp;
<a href="#getobject-class">Back to Top</a>

## Examples
GetObject go = new GetObject(); go.GetObjects(1,0); if( go.CommandResult() != Command.Result.Success ) ... use canceled or some other type of input was provided int object_count = go.ObjectCount(); for( int i=0; i<object_count; i++ ) { ObjectReference objref = go.Object(i); ON_Geometry geo = objref.Geometry(); ... }

## See Also


#### Reference
<a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />