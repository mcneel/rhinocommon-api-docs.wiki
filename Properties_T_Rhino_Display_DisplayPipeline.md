# DisplayPipeline Properties
 

The <a href="T_Rhino_Display_DisplayPipeline">DisplayPipeline</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayPipeline_DefaultCurveThickness">DefaultCurveThickness</a></td><td>
Gets the curve thickness as defined by the current display mode. Note: this only applies to curve objects, Brep and Mesh wires may have different settings.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayPipeline_DepthMode">DepthMode</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayPipeline_DisplayPipelineAttributes">DisplayPipelineAttributes</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayPipeline_DrawingGrips">DrawingGrips</a></td><td>
Gets a value that indicates whether the pipeline is currently in a grip drawing operation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayPipeline_DrawingSurfaces">DrawingSurfaces</a></td><td>
Gets a value that indicates whether the pipeline is currently in a surface drawing operation. Surface drawing means draw the shaded triangles of a mesh representing the surface (mesh, extrusion, or brep). This is useful when inside of a draw event or display conduit to check and see if the geometry is about to be drawn as a shaded set of triangles representing the geometry. See DrawingWires to check and see if the wireframe representation of the geometry is going to be drawn.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayPipeline_DrawingWires">DrawingWires</a></td><td>
Gets a value that indicates whether the pipeline is currently in a curve drawing operation. This is useful when inside of a draw event or display conduit to check and see if the geometry is about to be drawn is going to be drawing the wire representation of the geometry (mesh, extrusion, or brep). See DrawingSurfaces to check and see if the shaded mesh representation of the geometry is going to be drawn.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayPipeline_FrameSize">FrameSize</a></td><td>
Gets the size of the framebuffer that this pipeline is drawing to.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayPipeline_IsDynamicDisplay">IsDynamicDisplay</a></td><td>
Gets a value that indicates whether the viewport is in Dynamic Display state. Dynamic display is the state a viewport is in when it is rapidly redrawing because of an operation like panning or rotating. The pipeline will drop some level of detail while inside a dynamic display state to keep the frame rate as high as possible.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayPipeline_IsOpenGL">IsOpenGL</a></td><td>
Gets a value indicating whether or not this pipeline is drawing into an OpenGL context.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayPipeline_IsPrinting">IsPrinting</a></td><td>
Gets a value that indicates whether this pipeline is currently drawing for printing purposes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayPipeline_IsStereoMode">IsStereoMode</a></td><td>
Gets a value that indicates whether this pipeline is currently using an engine that is performing stereo style drawing. Stereo drawing is for providing an "enhanced 3-D" effect through stereo viewing devices.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayPipeline_ModelTransform">ModelTransform</a></td><td>
Gets or sets the current model transformation that is applied to vertices when drawing.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayPipeline_ModelTransformIsIdentity">ModelTransformIsIdentity</a></td><td>
Gets a value that indicates whether the Model Transform is an Identity transformation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayPipeline_NestLevel">NestLevel</a></td><td>
Gets the current nested viewport drawing level. This is used to know if you are currently inside the drawing of a nested viewport (detail object in Rhino). 
Nest level = 0 Drawing is occuring in a standard Rhino viewport or on the page viewport.

Nest level = 1 Drawing is occuring inside a detail view object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayPipeline_RenderPass">RenderPass</a></td><td>
Gets the current pass that the pipeline is in for drawing a frame. Typically drawing a frame requires a single pass through the DrawFrameBuffer function, but some special display effects can be achieved through drawing with multiple passes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayPipeline_ShadingRequired">ShadingRequired</a></td><td>
Gets or sets the "ShadingRequired" flag. This flag gets set inside the pipeline when a request is made to draw a shaded mesh but the current render engine doesn't support shaded mesh drawing...at this point the redraw mechanism will make sure everything will work the next time around.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayPipeline_StereoProjection">StereoProjection</a></td><td>
Gets the current stereo projection if stereo mode is on. 
0 = left

1 = right
 If stereo mode is not enables, this property always returns 0.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayPipeline_SupportsShading">SupportsShading</a></td><td>
Gets whether or not this pipeline supports shaded meshes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayPipeline_Viewport">Viewport</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_DisplayPipeline_ZBiasMode">ZBiasMode</a></td><td /></tr></table>&nbsp;
<a href="#displaypipeline-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayPipeline">DisplayPipeline Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />