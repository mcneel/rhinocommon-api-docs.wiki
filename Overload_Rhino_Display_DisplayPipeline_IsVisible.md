# DisplayPipeline.IsVisible Method 
 


## Overload List
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_DisplayPipeline_IsVisible_1">IsVisible(BoundingBox)</a></td><td>
Test a given box for visibility inside the view frustum under the current viewport and model transformation settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_DisplayPipeline_IsVisible_2">IsVisible(Point3d)</a></td><td>
Test a given 3d world coordinate point for visibility inside the view frustum under the current viewport and model transformation settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_DisplayPipeline_IsVisible">IsVisible(RhinoObject)</a></td><td>
Test a given object for visibility inside the view frustum under the current viewport and model transformation settings. This function calls a virtual IsVisibleFinal function that subclassed pipelines can add extra tests to. In the base class, this test only tests visibility based on the objects world coordinates location and does not pay attention to the object's attributes. NOTE: Use CRhinoDisplayPipeline::IsVisible() to perform "visibility" tests based on location (is some part of the object in the view frustum). Use CRhinoDisplayPipeline::IsActive() to perform "visibility" tests based on object type.</td></tr></table>&nbsp;
<a href="#displaypipeline.isvisible-method">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayPipeline">DisplayPipeline Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />