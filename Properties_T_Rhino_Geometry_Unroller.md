# Unroller Properties
 

The <a href="T_Rhino_Geometry_Unroller">Unroller</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Unroller_AbsoluteTolerance">AbsoluteTolerance</a></td><td>
Gets or sets the absolute tolerance for the unrolling operation. 
Absolute tolerance is used in the evaluation of new entities, such as intersections, reprojections and splits.

In the current implementation, absolute tolerance is used in tessellating rails, fitting curves and pulling back trims.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Unroller_ExplodeOutput">ExplodeOutput</a></td><td>
Gets or sets a value determining whether geometry should be exploded.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Unroller_ExplodeSpacing">ExplodeSpacing</a></td><td>
Gets or sets a value determining whether spacing should be exploded.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Unroller_RelativeTolerance">RelativeTolerance</a></td><td>
Gets or sets the relative tolerance for the unrolling operation. 
Relative tolerance is used in the evaluation of intrinsic properties, such as computations "along" the surface or brep.

In the current implementation, relative tolerance is used to decide if a surface is flat enough to try to unroll. That helps ease the scale dependency. The surface has to be linear in one direction within (length * RelativeTolerance) to be considered linear for that purpose. Otherwise smash will ignore that tolerance and unroll anything.</td></tr></table>&nbsp;
<a href="#unroller-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Unroller">Unroller Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />