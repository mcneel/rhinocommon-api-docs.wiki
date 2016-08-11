# GetPoint Properties
 

The <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Input_Custom_GetPoint_DynamicDrawColor">DynamicDrawColor</a></td><td>
Color used by CRhinoGetPoint::DynamicDraw to draw the current point and the line from the base point to the current point.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Input_Custom_GetPoint_FullFrameRedrawDuringGet">FullFrameRedrawDuringGet</a></td><td>
In the "RARE" case that you need to draw some depth buffered geometry during a Get() operation, setting this value to true will force entire frames to be redrawn while the user moves the mouse. This allows DisplayPipeline events to be triggered as well as OnPostDrawObjects NOTE!! Setting this value to true comes with a significant performance penalty because the scene needs to be fully regenerated every frame where the standard DynamicDraw event draws temporary decorations (geometry) on top of a static scene.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Input_Custom_GetPoint_Tag">Tag</a></td><td>
Gets or sets an arbitrary object that can be attached to this <a href="T_Rhino_Input_Custom_GetPoint">GetPoint</a> instance. Useful for passing some/ information that you may need in a DynamicDraw event since you can get at this Tag from the GetPointDrawEventArgs.</td></tr></table>&nbsp;
<a href="#getpoint-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetPoint">GetPoint Class</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />