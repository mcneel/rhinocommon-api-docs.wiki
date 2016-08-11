# TwistSpaceMorph Properties
 

The <a href="T_Rhino_Geometry_Morphs_TwistSpaceMorph">TwistSpaceMorph</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Morphs_TwistSpaceMorph_InfiniteTwist">InfiniteTwist</a></td><td>
If true, the deformation is constant throughout the object, even if the axis is shorter than the object. If false, the deformation takes place only the length of the axis.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_SpaceMorph_PreserveStructure">PreserveStructure</a></td><td>
true if the morph should be done in a way that preserves the structure of the geometry. In particular, for NURBS objects, true means that only the control points are moved. The PreserveStructure value does not affect the way meshes and points are morphed. The default is false.
 (Inherited from <a href="T_Rhino_Geometry_SpaceMorph">SpaceMorph</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_SpaceMorph_QuickPreview">QuickPreview</a></td><td>
true if the morph should be done as quickly as possible because the result is being used for some type of dynamic preview. If QuickPreview is true, the tolerance may be ignored. The QuickPreview value does not affect the way meshes and points are morphed. The default is false.
 (Inherited from <a href="T_Rhino_Geometry_SpaceMorph">SpaceMorph</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_SpaceMorph_Tolerance">Tolerance</a></td><td>
The desired accuracy of the morph. This value is primarily used for deforming surfaces and breps. The default is 0.0 and any value <= 0.0 is ignored by morphing functions. The Tolerance value does not affect the way meshes and points are morphed.
 (Inherited from <a href="T_Rhino_Geometry_SpaceMorph">SpaceMorph</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Morphs_TwistSpaceMorph_TwistAngleRadians">TwistAngleRadians</a></td><td>
Twist angle in radians.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Morphs_TwistSpaceMorph_TwistAxis">TwistAxis</a></td><td>
Axis to rotate about.</td></tr></table>&nbsp;
<a href="#twistspacemorph-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Geometry_Morphs_TwistSpaceMorph">TwistSpaceMorph Class</a><br /><a href="N_Rhino_Geometry_Morphs">Rhino.Geometry.Morphs Namespace</a><br />