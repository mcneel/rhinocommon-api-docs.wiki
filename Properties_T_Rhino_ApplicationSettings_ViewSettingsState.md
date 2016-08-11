# ViewSettingsState Properties
 

The <a href="T_Rhino_ApplicationSettings_ViewSettingsState">ViewSettingsState</a> type exposes the following members.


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
<a href="#viewsettingsstate-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_ApplicationSettings_ViewSettingsState">ViewSettingsState Class</a><br /><a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings Namespace</a><br />