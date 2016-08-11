# VisualAnalysisMode Class
 

Represents a base class for visual analysis modes. 
This class is abstract.



## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Display.VisualAnalysisMode<br />
**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public abstract class VisualAnalysisMode
```

**VB**<br />
``` VB
Public MustInherit Class VisualAnalysisMode
```

The VisualAnalysisMode type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Display_VisualAnalysisMode__ctor">VisualAnalysisMode</a></td><td>
Initializes a new instance of the VisualAnalysisMode class</td></tr></table>&nbsp;
<a href="#visualanalysismode-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_VisualAnalysisMode_Id">Id</a></td><td>
Gets the visual analysis mode GUID. The Guid is specified with the <a href="http://msdn2.microsoft.com/en-us/library/3zszt3c4" target="_blank">GuidAttribute</a> applied to the class.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_VisualAnalysisMode_Name">Name</a></td><td>
Gets the name of the analysis mode. It is used by the _What command and the object properties details window to describe the object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Display_VisualAnalysisMode_RhinoCurvatureColorAnalyisModeId">RhinoCurvatureColorAnalyisModeId</a></td><td>
Id for Rhino's built-in curvature color analysis mode. Surface curvature is shown using false color mapping.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Display_VisualAnalysisMode_RhinoCurvatureGraphAnalysisModeId">RhinoCurvatureGraphAnalysisModeId</a></td><td>
Id for Rhino's built-in curvature graphs analysis mode. Curvature hair is shown on curves and surfaces.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Display_VisualAnalysisMode_RhinoDraftAngleAnalysisModeId">RhinoDraftAngleAnalysisModeId</a></td><td>
Id for Rhino's built-in draft angle analysis mode. Draft angle is displayed using false colors.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Display_VisualAnalysisMode_RhinoEdgeAnalysisModeId">RhinoEdgeAnalysisModeId</a></td><td>
Id for Rhino's built-in edge analysis mode. Brep and mesh edges are shown in a selected color.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Display_VisualAnalysisMode_RhinoEmapAnalysisModeId">RhinoEmapAnalysisModeId</a></td><td>
Id for Rhino's built-in emap analysis mode. An environment map is shown on sufaces and meshes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Display_VisualAnalysisMode_RhinoThicknessAnalysisModeId">RhinoThicknessAnalysisModeId</a></td><td>
Id for Rhino's built-in thickness analysis mode.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Display_VisualAnalysisMode_RhinoZebraStripeAnalysisModeId">RhinoZebraStripeAnalysisModeId</a></td><td>
Id for Rhino's built-in zebra stripe analysis mode. Zebra stripes are shown on surfaces and meshes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_VisualAnalysisMode_ShowIsoCurves">ShowIsoCurves</a></td><td>
Gets true if this visual analysis mode will show isocuves on shaded surface objects. Often a mode's user interface will provide a way to change this setting. 
The default is false.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Display_VisualAnalysisMode_Style">Style</a></td><td>
Gets the visual analysis mode style.</td></tr></table>&nbsp;
<a href="#visualanalysismode-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Display_VisualAnalysisMode_DrawBrepObject">DrawBrepObject</a></td><td>
Draws one brep. Override this method to add your custom behavior. 
The default implementation does nothing.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Display_VisualAnalysisMode_DrawCurveObject">DrawCurveObject</a></td><td>
If Style==Wireframe, then the default decomposes the curve object into nurbs curve segments and calls the virtual DrawNurbsCurve for each segment.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Display_VisualAnalysisMode_DrawMesh">DrawMesh</a></td><td>
Draws a mesh. 
The default implementation does nothing.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Display_VisualAnalysisMode_DrawMeshObject">DrawMeshObject</a></td><td>
Draws one mesh. Override this method to add your custom behavior. 
The default implementation does nothing.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Display_VisualAnalysisMode_DrawNurbsCurve">DrawNurbsCurve</a></td><td>
Draws a NURBS curve. This is a good function to override for analysis modes like curvature hair display. 
The default implementation does nothing.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Display_VisualAnalysisMode_DrawNurbsSurface">DrawNurbsSurface</a></td><td>
Draws a NURBS surface. This is a good function to override to display object-related meshes. 
The default implementation does nothing.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Display_VisualAnalysisMode_DrawPointCloudObject">DrawPointCloudObject</a></td><td>
Draws one point cloud. Override this method to add your custom behavior. 
The default implementation does nothing.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Display_VisualAnalysisMode_DrawPointObject">DrawPointObject</a></td><td>
Draws one point. Override this method to add your custom behavior. 
The default implementation does nothing.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_VisualAnalysisMode_EnableUserInterface">EnableUserInterface</a></td><td>
Turns the analysis mode's user interface on and off. For Rhino's built in modes this opens or closes the modeless dialog that controls the analysis mode's display settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_VisualAnalysisMode_Find">Find(Guid)</a></td><td>
Finds a visual analysis mode by guid.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_VisualAnalysisMode_Find_1">Find(Type)</a></td><td>
Finds a visual analysis mode by type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Display_VisualAnalysisMode_ObjectSupportsAnalysisMode">ObjectSupportsAnalysisMode</a></td><td>
Gets a value indicating if this visual analysis mode can be used on a given Rhino object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Display_VisualAnalysisMode_Register">Register</a></td><td>
Registers a custom visual analysis mode for use in Rhino. It is OK to call register multiple times for a single custom analysis mode type, since subsequent register calls will notice that the type has already been registered.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Display_VisualAnalysisMode_SetUpDisplayAttributes">SetUpDisplayAttributes</a></td><td>
If an analysis mode needs to modify display attributes, this is the place to do it. In particular, Style==Texture, then this function must be overridden.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Display_VisualAnalysisMode_UpdateVertexColors">UpdateVertexColors</a></td><td>
If Style==falseColor, then this virtual function must be overridden. Rhino calls this function when it is time for to set the false colors on the analysis mesh vertices. For breps, there is one mesh per face. For mesh objects there is a single mesh.</td></tr></table>&nbsp;
<a href="#visualanalysismode-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_Display">Rhino.Display Namespace</a><br />