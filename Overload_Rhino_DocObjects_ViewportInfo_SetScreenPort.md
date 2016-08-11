# ViewportInfo.SetScreenPort Method 
 


## Overload List
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_SetScreenPort">SetScreenPort(Rectangle)</a></td><td>
Gets the location of viewport in pixels. 
See value meanings in <a href="M_Rhino_DocObjects_ViewportInfo_SetScreenPort_2">SetScreenPort</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_SetScreenPort_1">SetScreenPort(Rectangle, Int32, Int32)</a></td><td>
Gets the location of viewport in pixels. 
See value meanings in <a href="M_Rhino_DocObjects_ViewportInfo_SetScreenPort_2">SetScreenPort</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_ViewportInfo_SetScreenPort_2">SetScreenPort(Int32, Int32, Int32, Int32, Int32, Int32)</a></td><td>
Location of viewport in pixels. These are provided so you can set the port you are using and get the appropriate transformations to and from screen space. // For a Windows window / int width = width of window client area in pixels; / int height = height of window client area in pixels; / port_left = 0; / port_right = width; / port_top = 0; / port_bottom = height; / port_near = 0; / port_far = 1; / SetScreenPort( port_left, port_right, / port_bottom, port_top, / port_near, port_far );</td></tr></table>&nbsp;
<a href="#viewportinfo.setscreenport-method">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ViewportInfo">ViewportInfo Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />