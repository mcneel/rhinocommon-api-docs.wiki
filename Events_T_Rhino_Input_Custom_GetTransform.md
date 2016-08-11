# GetTransform Events
 

The <a href="T_Rhino_Input_Custom_GetTransform">GetTransform</a> type exposes the following members.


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
<a href="#gettransform-events">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetTransform">GetTransform Class</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />