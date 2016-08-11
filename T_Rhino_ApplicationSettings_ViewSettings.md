# ViewSettings Class
 

Contains static methods and properties to control view settings.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.ApplicationSettings.ViewSettings<br />
**Namespace:**&nbsp;<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static class ViewSettings
```

**VB**<br />
``` VB
Public NotInheritable Class ViewSettings
```

The ViewSettings type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ViewSettings_AlwaysPanParallelViews">AlwaysPanParallelViews</a></td><td>
Gets or sets the 'always pan parallel views' value. 
If the view is not looking straight at the construction plane, then sets parallel viewports so they will not rotate.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ViewSettings_DefinedViewSetCPlane">DefinedViewSetCPlane</a></td><td>
Gets or sets the 'named views set CPlane' value. 
When true, restoring a named view causes the construction plane saved with that view to also restore.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ViewSettings_DefinedViewSetProjection">DefinedViewSetProjection</a></td><td>
Gets or sets the 'named views set projection' value. 
When true, restoring a named view causes the viewport projection saved with the view to also restore.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ViewSettings_LinkedViewports">LinkedViewports</a></td><td>
Gets or sets the 'linked views' activated setting. 
true enables real-time view synchronization. When a standard view is manipulated, the camera lens length of all parallel projection viewports are set to match the current viewport.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ViewSettings_PanReverseKeyboardAction">PanReverseKeyboardAction</a></td><td>
Gets or sets if panning with the keyboard is reversed. 
false, then Rhino pans the camera in the direction of the arrow key you press. true, then Rhino pans the scene instead.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ViewSettings_PanScreenFraction">PanScreenFraction</a></td><td>
Gets or sets the faction used as multiplier to pan the screen.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ViewSettings_RotateCircleIncrement">RotateCircleIncrement</a></td><td>
Gets or sets the rotation increment. 
When the user rotates a view with the keyboard, Rhino rotates the view in steps. The usual step is 1/60th of a circle, which equals six degrees.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ViewSettings_RotateReverseKeyboard">RotateReverseKeyboard</a></td><td>
Gets or sets the rotation direction. 
If true, then Rhino rotates the camera around the scene, otherwise, rotates the scene itself.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ViewSettings_RotateToView">RotateToView</a></td><td>
Gets or sets the rotation reference. 
If true, then the views rotates relative to the view axes; false, than relative to the world x, y, and z axes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ViewSettings_SingleClickMaximize">SingleClickMaximize</a></td><td>
Gets or sets the 'single-click maximize' value. 
When true, maximizing a viewport needs a single click on the viewport title rather than a double-click.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_ViewSettings_ZoomScale">ZoomScale</a></td><td>
Gets or sets the step size for zooming with a wheeled mouse or the Page Up and Page Down keys.</td></tr></table>&nbsp;
<a href="#viewsettings-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_ViewSettings_GetCurrentState">GetCurrentState</a></td><td>
Gets the current settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_ViewSettings_GetDefaultState">GetDefaultState</a></td><td>
Gets the view factory settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_ViewSettings_RestoreDefaults">RestoreDefaults</a></td><td>
Updates from the default setting state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_ViewSettings_UpdateFromState">UpdateFromState</a></td><td>
Updates from a particular setting state.</td></tr></table>&nbsp;
<a href="#viewsettings-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings Namespace</a><br />