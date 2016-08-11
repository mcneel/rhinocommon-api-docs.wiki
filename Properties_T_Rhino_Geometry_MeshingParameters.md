# MeshingParameters Properties
 

The <a href="T_Rhino_Geometry_MeshingParameters">MeshingParameters</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Geometry_MeshingParameters_Coarse">Coarse</a></td><td>
Gets meshing parameters for coarse meshing. 
This corresponds with the "Jagged and Faster" default in Rhino.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshingParameters_ComputeCurvature">ComputeCurvature</a></td><td>
Gets or sets a value indicating whether or not surface curvature data will be embedded in the mesh.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Geometry_MeshingParameters_Default">Default</a></td><td>
Get default meshing parameters.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshingParameters_GridAmplification">GridAmplification</a></td><td>
Gets or sets the grid amplification factor. Values lower than 1.0 will decrease the number of initial quads, values higher than 1.0 will increase the number of initial quads.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshingParameters_GridAngle">GridAngle</a></td><td>
Gets or sets the maximum allowed angle difference (in radians) for a single sampling quad. The angle pertains to the surface normals.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshingParameters_GridAspectRatio">GridAspectRatio</a></td><td>
Gets or sets the maximum allowed aspect ratio of sampling quads.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshingParameters_GridMaxCount">GridMaxCount</a></td><td>
Gets or sets the maximum number of grid quads in the initial sampling grid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshingParameters_GridMinCount">GridMinCount</a></td><td>
Gets or sets the minimum number of grid quads in the initial sampling grid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshingParameters_JaggedSeams">JaggedSeams</a></td><td>
Gets or sets whether or not the mesh is allowed to have jagged seams. When this flag is set to true, meshes on either side of a Brep Edge will not match up.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshingParameters_MaximumEdgeLength">MaximumEdgeLength</a></td><td>
Gets or sets the maximum allowed mesh edge length.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Geometry_MeshingParameters_Minimal">Minimal</a></td><td>
Gets minimal meshing parameters.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshingParameters_MinimumEdgeLength">MinimumEdgeLength</a></td><td>
Gets or sets the minimum allowed mesh edge length.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshingParameters_MinimumTolerance">MinimumTolerance</a></td><td>
Gets or sets the minimum tolerance.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshingParameters_RefineAngle">RefineAngle</a></td><td>
Gets or sets the mesh parameter refine angle.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshingParameters_RefineGrid">RefineGrid</a></td><td>
Gets or sets a value indicating whether or not the sampling grid can be refined when certain tolerances are not met.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshingParameters_RelativeTolerance">RelativeTolerance</a></td><td>
Gets or sets the relative tolerance.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshingParameters_SimplePlanes">SimplePlanes</a></td><td>
Gets or sets a value indicating whether or not planar areas are allowed to be meshed in a simplified manner.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_Geometry_MeshingParameters_Smooth">Smooth</a></td><td>
Gets meshing parameters for smooth meshing. 
This corresponds with the "Smooth and Slower" default in Rhino.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshingParameters_Tolerance">Tolerance</a></td><td>
Gets or sets the maximum allowed edge deviation. This tolerance is measured between the center of the mesh edge and the surface.</td></tr></table>&nbsp;
<a href="#meshingparameters-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_MeshingParameters">MeshingParameters Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />