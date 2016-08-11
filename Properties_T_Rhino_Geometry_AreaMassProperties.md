# AreaMassProperties Properties
 

The <a href="T_Rhino_Geometry_AreaMassProperties">AreaMassProperties</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_Area">Area</a></td><td>
Gets the area solution.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_AreaError">AreaError</a></td><td>
Gets the uncertainty in the area calculation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_Centroid">Centroid</a></td><td>
Gets the area centroid in the world coordinate system.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_CentroidCoordinatesMomentsOfInertia">CentroidCoordinatesMomentsOfInertia</a></td><td>
Moments of inertia with respect to centroid coordinate system. X = integral of ((y-y0)^2 + (z-z0)^2) dm Y = integral of ((z-z0)^2 + (x-x0)^2) dm Z = integral of ((z-z0)^2 + (y-y0)^2) dm where (x0,y0,z0) = centroid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_CentroidCoordinatesMomentsOfInertiaError">CentroidCoordinatesMomentsOfInertiaError</a></td><td>
Uncertainty in centroid coordinates moments of inertia calculation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_CentroidCoordinatesRadiiOfGyration">CentroidCoordinatesRadiiOfGyration</a></td><td>
Radii of gyration with respect to centroid coordinate system. X = sqrt(integral of ((y-y0)^2 + (z-z0)^2) dm/M) Y = sqrt(integral of ((z-z0)^2 + (x-x0)^2) dm/M) Z = sqrt(integral of ((z-z0)^2 + (y-y0)^2) dm/M) where (x0,y0,z0) = centroid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_CentroidCoordinatesSecondMoments">CentroidCoordinatesSecondMoments</a></td><td>
Second moments with respect to centroid coordinate system. X = integral of (x-x0)^2 dm Y = integral of (y-y0)^2 dm Z = integral of (z-z0)^2 dm where (x0,y0,z0) = centroid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_CentroidCoordinatesSecondMomentsError">CentroidCoordinatesSecondMomentsError</a></td><td>
Uncertainty in centroid coordinates second moments calculation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_CentroidError">CentroidError</a></td><td>
Gets the uncertainty in the centroid calculation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_WorldCoordinatesFirstMoments">WorldCoordinatesFirstMoments</a></td><td>
Returns the world coordinate first moments if they were able to be calculated. X is integral of "x dm" over the area Y is integral of "y dm" over the area Z is integral of "z dm" over the area.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_WorldCoordinatesFirstMomentsError">WorldCoordinatesFirstMomentsError</a></td><td>
Uncertainty in world coordinates first moments calculation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_WorldCoordinatesMomentsOfInertia">WorldCoordinatesMomentsOfInertia</a></td><td>
The moments of inertia about the world coordinate axes. X = integral of (y^2 + z^2) dm Y = integral of (z^2 + x^2) dm Z = integral of (z^2 + y^2) dm.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_WorldCoordinatesMomentsOfInertiaError">WorldCoordinatesMomentsOfInertiaError</a></td><td>
Uncertainty in world coordinates moments of inertia calculation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_WorldCoordinatesProductMoments">WorldCoordinatesProductMoments</a></td><td>
Returns the world coordinate product moments if they were able to be calculated. X is integral of "xy dm" over the area Y is integral of "yz dm" over the area Z is integral of "zx dm" over the area.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_WorldCoordinatesProductMomentsError">WorldCoordinatesProductMomentsError</a></td><td>
Uncertainty in world coordinates second moments calculation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_WorldCoordinatesRadiiOfGyration">WorldCoordinatesRadiiOfGyration</a></td><td>
Radii of gyration with respect to world coordinate system. X = sqrt(integral of (y^2 + z^2) dm/M) Y = sqrt(integral of (z^2 + x^2) dm/M) Z = sqrt(integral of (z^2 + y^2) dm/M)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_WorldCoordinatesSecondMoments">WorldCoordinatesSecondMoments</a></td><td>
Returns the world coordinate first moments if they were able to be calculated. X is integral of "xx dm" over the area Y is integral of "yy dm" over the area Z is integral of "zz dm" over the area.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_AreaMassProperties_WorldCoordinatesSecondMomentsError">WorldCoordinatesSecondMomentsError</a></td><td>
Uncertainty in world coordinates second moments calculation.</td></tr></table>&nbsp;
<a href="#areamassproperties-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_AreaMassProperties">AreaMassProperties Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />