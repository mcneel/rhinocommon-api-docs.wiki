# DisplayPipeline Events
 

The <a href="T_Rhino_Display_DisplayPipeline">DisplayPipeline</a> type exposes the following members.


## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_Display_DisplayPipeline_CalculateBoundingBox">CalculateBoundingBox</a></td><td /></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_Display_DisplayPipeline_CalculateBoundingBoxZoomExtents">CalculateBoundingBoxZoomExtents</a></td><td>
Calculate a bounding to include in the Zoom Extents command.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_Display_DisplayPipeline_DrawForeground">DrawForeground</a></td><td>
Called after all non-highlighted objects have been drawn and PostDrawObjects has been called. Depth writing and testing are turned OFF. If you want to draw with depth writing/testing, see PostDrawObjects.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_Display_DisplayPipeline_DrawOverlay">DrawOverlay</a></td><td>
If Rhino is in a feedback mode, the draw overlay call allows for temporary geometry to be drawn on top of everything in the scene. This is similar to the dynamic draw routine that occurs with custom get point.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_Display_DisplayPipeline_ObjectCulling">ObjectCulling</a></td><td /></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_Display_DisplayPipeline_PostDrawObjects">PostDrawObjects</a></td><td>
Called after all non-highlighted objects have been drawn. Depth writing and testing are still turned on. If you want to draw without depth writing/testing, see DrawForeground.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_Display_DisplayPipeline_PreDrawObject">PreDrawObject</a></td><td>
Called right before an individual object is being drawn. NOTE: Do not use this event unless you absolutely need to. It is called for every object in the document and can slow disply down if a large number of objects exist in the document</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_Display_DisplayPipeline_PreDrawObjects">PreDrawObjects</a></td><td>
Called before objects are been drawn. Depth writing and testing are on.</td></tr></table>&nbsp;
<a href="#displaypipeline-events">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayPipeline">DisplayPipeline Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />