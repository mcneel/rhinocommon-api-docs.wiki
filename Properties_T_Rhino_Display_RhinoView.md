# RhinoView Properties
 

The <a href="T_Rhino_Display_RhinoView">RhinoView</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Display_RhinoView_ActiveViewport">ActiveViewport</a></td><td>
The ActiveViewport is the same as the MainViewport for standard RhinoViews. In a RhinoPageView, the active viewport may be the RhinoViewport of a child detail object. Most of the time, you will use ActiveViewport unless you explicitly need to work with the main viewport.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_ActiveViewportID">ActiveViewportID</a></td><td>
Returns viewport ID for the active viewport. Faster than ActiveViewport function when working with page views.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_Bounds">Bounds</a></td><td>
Gets the size and location of the view including its nonclient elements, in pixels, relative to the parent control.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_ClientRectangle">ClientRectangle</a></td><td>
Gets the rectangle that represents the client area of the view.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_Document">Document</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Display_RhinoView_EnableDrawing">EnableDrawing</a></td><td>
Gets or sets the 'drawing enabled' flag. By default, drawing is enabled. 
There are some rare situations where scipts want to disable drawing for a while.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_Floating">Floating</a></td><td>
Floating state of RhinoView. if true, then the view will be in a floating frame window. Otherwise the view will be embeded in the main frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_Handle">Handle</a></td><td>
Gets the window handle that this view is bound to.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_MainViewport">MainViewport</a></td><td>
A RhinoView contains a "main viewport" that fills the entire view client window. RhinoPageViews may also contain nested child RhinoViewports for implementing detail viewports. The MainViewport will always return this RhinoView's m_vp.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_Maximized">Maximized</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_ScreenRectangle">ScreenRectangle</a></td><td>
Gets the rectangle that represents the client area of the view in screen coordinates.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_TitleVisible">TitleVisible</a></td><td>
Visibility of the viewport title window.</td></tr></table>&nbsp;
<a href="#rhinoview-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Display_RhinoView">RhinoView Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />