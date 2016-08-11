# RhinoPageView Properties
 

The <a href="T_Rhino_Display_RhinoPageView">RhinoPageView</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoPageView_ActiveViewport">ActiveViewport</a></td><td>
The ActiveViewport is the same as the MainViewport for standard RhinoViews. In a RhinoPageView, the active viewport may be the RhinoViewport of a child detail object. Most of the time, you will use ActiveViewport unless you explicitly need to work with the main viewport.
 (Overrides <a href="P_Rhino_Display_RhinoView_ActiveViewport">RhinoView.ActiveViewport</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoPageView_ActiveViewportID">ActiveViewportID</a></td><td> (Overrides <a href="P_Rhino_Display_RhinoView_ActiveViewportID">RhinoView.ActiveViewportID</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_Bounds">Bounds</a></td><td>
Gets the size and location of the view including its nonclient elements, in pixels, relative to the parent control.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_ClientRectangle">ClientRectangle</a></td><td>
Gets the rectangle that represents the client area of the view.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_Document">Document</a></td><td> (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_Floating">Floating</a></td><td>
Floating state of RhinoView. if true, then the view will be in a floating frame window. Otherwise the view will be embeded in the main frame.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_Handle">Handle</a></td><td>
Gets the window handle that this view is bound to.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_MainViewport">MainViewport</a></td><td>
A RhinoView contains a "main viewport" that fills the entire view client window. RhinoPageViews may also contain nested child RhinoViewports for implementing detail viewports. The MainViewport will always return this RhinoView's m_vp.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_Maximized">Maximized</a></td><td> (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Display_RhinoPageView_PageHeight">PageHeight</a></td><td>
Height of the page in the document's PageUnitSystem</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Display_RhinoPageView_PageIsActive">PageIsActive</a></td><td>
true if the page is active instead of any detail views. This occurs when the MainViewport.Id == ActiveViewportID.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Display_RhinoPageView_PageName">PageName</a></td><td>
Same as the MainViewport.Name.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoPageView_PageNumber">PageNumber</a></td><td>
Gets or sets the runtime page number and updates the page number for all of the other pages. The first page has a value of 0</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Display_RhinoPageView_PageWidth">PageWidth</a></td><td>
Width of the page in the document's PageUnitSystem</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_ScreenRectangle">ScreenRectangle</a></td><td>
Gets the rectangle that represents the client area of the view in screen coordinates.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_RhinoView_TitleVisible">TitleVisible</a></td><td>
Visibility of the viewport title window.
 (Inherited from <a href="T_Rhino_Display_RhinoView">RhinoView</a>.)</td></tr></table>&nbsp;
<a href="#rhinopageview-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Display_RhinoPageView">RhinoPageView Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />