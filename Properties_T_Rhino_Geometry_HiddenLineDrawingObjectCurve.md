# HiddenLineDrawingObjectCurve Properties
 

The <a href="T_Rhino_Geometry_HiddenLineDrawingObjectCurve">HiddenLineDrawingObjectCurve</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_HiddenLineDrawingObjectCurve_ClippingPlaneIndex">ClippingPlaneIndex</a></td><td>
Index into HiddenLineDrawing.ClippingPlanes when SilhouetteType == SilhouetteType.SectionCut.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_HiddenLineDrawingObjectCurve_Index">Index</a></td><td>
Index of this object in HiddenLineDrawing.FullCurves.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_HiddenLineDrawingObjectCurve_IsProjecting">IsProjecting</a></td><td>
Returns true if all the non clipped portions of this curve are projecting.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_HiddenLineDrawingObjectCurve_IsValid">IsValid</a></td><td>
Verifies the object is valid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_HiddenLineDrawingObjectCurve_OriginalDomainStart">OriginalDomainStart</a></td><td>
Initialized to RhinoMath.UnsetValue. Valid if the full curve is closed. Rejoin can reparmeterize the curve by moving the seam. When this has been done the original domain start is stored here.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_HiddenLineDrawingObjectCurve_Parameters">Parameters</a></td><td>
Increasing, partition of curve.Domain.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_HiddenLineDrawingObjectCurve_Segments">Segments</a></td><td>
The HiddenLineDrawingCurve objects that make up this full curve.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_HiddenLineDrawingObjectCurve_SilhouetteType">SilhouetteType</a></td><td>
The silhouette event type</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_HiddenLineDrawingObjectCurve_SourceObject">SourceObject</a></td><td>
Return the source object that this curve came from</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_HiddenLineDrawingObjectCurve_SourceObjectComponentIndex">SourceObjectComponentIndex</a></td><td>
Component of source object part that generated this curve.</td></tr></table>&nbsp;
<a href="#hiddenlinedrawingobjectcurve-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_HiddenLineDrawingObjectCurve">HiddenLineDrawingObjectCurve Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />