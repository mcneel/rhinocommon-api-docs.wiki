# ModelAidSettings Class
 

Contains static methods and properties to modify model aid settings.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.ApplicationSettings.ModelAidSettings<br />
**Namespace:**&nbsp;<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static class ModelAidSettings
```

**VB**<br />
``` VB
Public NotInheritable Class ModelAidSettings
```

The ModelAidSettings type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_AltPlusArrow">AltPlusArrow</a></td><td>
true means Alt+arrow is used for nudging.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_AutoGumballEnabled">AutoGumballEnabled</a></td><td>
When AutoGumball is on, a gumball automatically appears when objects are prepicked.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_ControlPolygonDisplayDensity">ControlPolygonDisplayDensity</a></td><td>
Gets or sets the control polygon display density.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_CtrlNudgeKeyStep">CtrlNudgeKeyStep</a></td><td>
Gets or sets the Ctrl-key based nudge step amount.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_DisplayControlPolygon">DisplayControlPolygon</a></td><td>
Gets or sets the enabled state of Rhino's display control polygon.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_ExtendToApparentIntersection">ExtendToApparentIntersection</a></td><td>
Gets or sets the enabled state of Rhino's extend to apparent intersections.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_ExtendTrimLines">ExtendTrimLines</a></td><td>
Gets or sets the enabled state of Rhino's extend trim lines.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_GridSnap">GridSnap</a></td><td>
Gets or sets the enabled state of Rhino's grid snap modeling aid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_HighlightControlPolygon">HighlightControlPolygon</a></td><td>
Gets or sets the enabled state of Rhino's highlight dialog modeling aid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_MousePickboxRadius">MousePickboxRadius</a></td><td>
radius of mouse pick box in pixels.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_NudgeKeyStep">NudgeKeyStep</a></td><td>
Gets or sets the nudge step amount.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_NudgeMode">NudgeMode</a></td><td>
0 = world, 1 = cplane, 2 = view, 3 = uvn, -1 = not set.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_Ortho">Ortho</a></td><td>
Gets or sets the enabled state of Rhino's ortho modeling aid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_OrthoAngle">OrthoAngle</a></td><td>
Gets or sets the base orthogonal angle.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_Osnap">Osnap</a></td><td>
Enables or disables Rhino's object snap modeling aid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_OsnapCursorMode">OsnapCursorMode</a></td><td>
Gets or sets the OSnap cursor mode.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_OsnapModes">OsnapModes</a></td><td>
Returns or sets Rhino's current object snap mode. The mode is a bitwise value based on the OsnapModes enumeration.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_OsnapPickboxRadius">OsnapPickboxRadius</a></td><td>
Enables or disables Rhino's planar modeling aid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_Planar">Planar</a></td><td>
Gets or sets the enabled state of Rhino's Planar modeling aid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_PointDisplay">PointDisplay</a></td><td>
Gets or sets the point display mode.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_ProjectSnapToCPlane">ProjectSnapToCPlane</a></td><td>
Gets or sets the enabled state of Rhino's Project modeling aid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_ShiftNudgeKeyStep">ShiftNudgeKeyStep</a></td><td>
Gets or sets the Shift-key based nudge step amount.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_SnappyGumballEnabled">SnappyGumballEnabled</a></td><td>
When SnappyGumball is on, a dragging a gumball moves the center point. When snappy gumball is off, dragging a gumball moves the mouse down point.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_SnapToLocked">SnapToLocked</a></td><td>
Gets or sets the locked state of the snap modeling aid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_UniversalConstructionPlaneMode">UniversalConstructionPlaneMode</a></td><td>
Gets or sets the locked state of the snap modeling aid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ModelAidSettings_UseHorizontalDialog">UseHorizontalDialog</a></td><td>
Gets or sets the enabled state of Rhino's use horizontal dialog modeling aid.</td></tr></table>&nbsp;
<a href="#modelaidsettings-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_ModelAidSettings_GetCurrentState">GetCurrentState</a></td><td>
Gets the current settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_ModelAidSettings_GetDefaultState">GetDefaultState</a></td><td>
Gets the factory settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_ModelAidSettings_UpdateFromState">UpdateFromState</a></td><td>
Updates from a particular setting state.</td></tr></table>&nbsp;
<a href="#modelaidsettings-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings Namespace</a><br />