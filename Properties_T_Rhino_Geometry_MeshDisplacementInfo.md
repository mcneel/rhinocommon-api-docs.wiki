# MeshDisplacementInfo Properties
 

The <a href="T_Rhino_Geometry_MeshDisplacementInfo">MeshDisplacementInfo</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshDisplacementInfo_Black">Black</a></td><td>
Value considered lowest point in the displacement.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshDisplacementInfo_BlackMove">BlackMove</a></td><td>
The amount of displacement for the black color in the texture.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshDisplacementInfo_ChannelNumber">ChannelNumber</a></td><td>
Mapping channel number for the displacement mapping.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshDisplacementInfo_FaceLimit">FaceLimit</a></td><td>
Runs a mesh reduction as a post process o simplify the result of displacement to meet the specified number of faces.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshDisplacementInfo_FairingAmount">FairingAmount</a></td><td>
Straightens rough feature edges. The value specifies the number of passes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshDisplacementInfo_InstanceTransform">InstanceTransform</a></td><td>
Instance transformation of the mesh.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshDisplacementInfo_Mapping">Mapping</a></td><td>
The texture mapping of the mesh.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshDisplacementInfo_MappingTransform">MappingTransform</a></td><td>
Texture mapping transform.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshDisplacementInfo_MemoryLimit">MemoryLimit</a></td><td>
Specifies how much memory can be allocated for use by the displacement mesh. Value in megabytes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshDisplacementInfo_PostWeldAngle">PostWeldAngle</a></td><td>
Specifies the maximum angle between face normals of adjacent faces that will get welded together.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshDisplacementInfo_RefineSensitivity">RefineSensitivity</a></td><td>

Specifies how sensitive the divider for contrasts is on the displacement texture.

Specify 1 to split all mesh edges on each refine step.

Specify 0.99 to make even slight contrasts on the displacement texture cause edges to be split.

Specifying 0.01 only splits edges where heavy contrast exists.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshDisplacementInfo_RefineStepCount">RefineStepCount</a></td><td>
Specifies the number of refinement passes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshDisplacementInfo_SweepPitch">SweepPitch</a></td><td>
Specifies how densely the object is initially subdivided. The lower the value, the higher the resolution of the displaced mesh.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshDisplacementInfo_Texture">Texture</a></td><td>
The texture used as displacement.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshDisplacementInfo_White">White</a></td><td>
Value considered highest point of the displacement texture.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_MeshDisplacementInfo_WhiteMove">WhiteMove</a></td><td>
The amount of displacement for the white color in the texture.</td></tr></table>&nbsp;
<a href="#meshdisplacementinfo-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_MeshDisplacementInfo">MeshDisplacementInfo Class</a><br /><a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />