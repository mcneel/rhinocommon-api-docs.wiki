# ViewSettingsState Class
 

Represents a snapshot of <a href="T_Rhino_ApplicationSettings_ViewSettings">ViewSettings</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.ApplicationSettings.ViewSettingsState<br />
**Namespace:**&nbsp;<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class ViewSettingsState
```

**VB**<br />
``` VB
Public Class ViewSettingsState
```

The ViewSettingsState type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_ViewSettingsState_AlwaysPanParallelViews">AlwaysPanParallelViews</a></td><td>
Gets or sets the 'always pan parallel views' value. 
If the view is not looking straight at the construction plane, then sets parallel viewports so they will not rotate.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_ViewSettingsState_DefinedViewSetCPlane">DefinedViewSetCPlane</a></td><td>
Gets or sets the 'named views set CPlane' value. 
When true, restoring a named view causes the construction plane saved with that view to also restore.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_ViewSettingsState_DefinedViewSetProjection">DefinedViewSetProjection</a></td><td>
Gets or sets the 'named views set projection' value. 
When true, restoring a named view causes the viewport projection saved with the view to also restore.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_ViewSettingsState_LinkedViewports">LinkedViewports</a></td><td>
Gets or sets the 'linked views' activated setting. 
true enables real-time view synchronization. When a standard view is manipulated, the camera lens length of all parallel projection viewports are set to match the current viewport.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_ViewSettingsState_PanReverseKeyboardAction">PanReverseKeyboardAction</a></td><td>
Gets or sets if panning with the keyboard is reversed. 
false, then Rhino pans the camera in the direction of the arrow key you press. true, then Rhino pans the scene instead.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_ViewSettingsState_PanScreenFraction">PanScreenFraction</a></td><td>
Gets or sets the faction used as multiplier to pan the screen.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_ViewSettingsState_RotateCircleIncrement">RotateCircleIncrement</a></td><td>
Gets or sets the rotation increment. 
When the user rotates a view with the keyboard, Rhino rotates the view in steps. The usual step is 1/60th of a circle, which equals six degrees.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_ViewSettingsState_RotateReverseKeyboard">RotateReverseKeyboard</a></td><td>
Gets or sets the rotation direction. 
If true, then Rhino rotates the camera around the scene, otherwise, rotates the scene itself.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_ViewSettingsState_RotateToView">RotateToView</a></td><td>
Gets or sets the rotation reference. 
If true, then the views rotates relative to the view axes; false, than relative to the world x, y, and z axes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_ViewSettingsState_SingleClickMaximize">SingleClickMaximize</a></td><td>
Gets or sets the 'single-click maximize' value. 
When true, maximizing a viewport needs a single click on the viewport title rather than a double-click.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_ApplicationSettings_ViewSettingsState_ZoomScale">ZoomScale</a></td><td>
Gets or sets the step size for zooming with a wheeled mouse or the Page Up and Page Down keys.</td></tr></table>&nbsp;
<a href="#viewsettingsstate-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#viewsettingsstate-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings Namespace</a><br />