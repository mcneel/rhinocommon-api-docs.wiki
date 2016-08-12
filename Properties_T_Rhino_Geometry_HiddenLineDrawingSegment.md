# HiddenLineDrawingSegment Properties
 

The <a href="T_Rhino_Geometry_HiddenLineDrawingSegment">HiddenLineDrawingSegment</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_HiddenLineDrawingSegment_CurveGeometry">CurveGeometry</a></td><td>
The actual curve geometry</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_HiddenLineDrawingSegment_CurveSideFills">CurveSideFills</a></td><td>
The SideFill fields are only valid for visible curves. With respect to the HiddenLineDrawing, the region to the left (or right respecively) of this curve is described by CurveSideFills[0] or CurveSideFills[1], respectively. If exactly one of these regions is empty this is a scene silhouette. If this region conains a surface it is either a surface which in 3-D is adjacent to this edge or it an surface that is further away from the camera, we call this a shadow surface. unknown is used for unset values and for projecting curves</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_HiddenLineDrawingSegment_Index">Index</a></td><td>
Index of this curve in HiddenLineDrawing.Curves.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_HiddenLineDrawingSegment_IsSceneSilhouette">IsSceneSilhouette</a></td><td>
Returns true if this curve is a scene silhoutte.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_HiddenLineDrawingSegment_ParentCurve">ParentCurve</a></td><td>
This curve is a subcurve of the returned HiddenLineDrawingFullCurve object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_HiddenLineDrawingSegment_SegmentVisibility">SegmentVisibility</a></td><td>
Returns the segment's visibility</td></tr></table>&nbsp;
<a href="#hiddenlinedrawingsegment-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_HiddenLineDrawingSegment">HiddenLineDrawingSegment Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />