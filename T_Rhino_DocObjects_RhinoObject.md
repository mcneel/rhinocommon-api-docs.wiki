# RhinoObject Class
 

Represents an object in the document. 
RhinoObjects should only ever be creatable by the RhinoDoc.



## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.DocObjects.RhinoObject<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="#inheritance-hierarchy" />
**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class RhinoObject
```

**VB**<br />
``` VB
Public Class RhinoObject
```

The RhinoObject type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_Attributes">Attributes</a></td><td>
Gets or sets the object attributes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_Document">Document</a></td><td>
Gets the document that owns this object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_Geometry">Geometry</a></td><td>
Gets the underlying geometry for this object. 
All rhino objects are composed of geometry and attributes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_GripsOn">GripsOn</a></td><td>
Gets or sets the activation state of object default editing grips.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_GripsSelected">GripsSelected</a></td><td>
true if grips are turned on and at least one is selected.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_GroupCount">GroupCount</a></td><td>
Number of groups object belongs to.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_HasDynamicTransform">HasDynamicTransform</a></td><td>
True if the object has a dynamic transformation</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_Id">Id</a></td><td>
Every object has a Guid (globally unique identifier, also known as UUID, or universally unique identifier). The default value is Guid.Empty. 
When an object is added to a model, the value is checked. If the value is Guid.Empty, a new Guid is created. If the value is not null but it is already used by another object in the model, a new Guid is created. If the value is not Guid.Empty and it is not used by another object in the model, then that value persists. When an object is updated, by a move for example, the value of ObjectId persists.

This value is the same as the one returned by this.Attributes.ObjectId.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsDeletable">IsDeletable</a></td><td>
Some objects cannot be deleted, like grips on lights and annotation objects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsDeleted">IsDeleted</a></td><td>
true if the object is deleted. Deleted objects are kept by the document for undo purposes. Call RhinoDoc.UndeleteObject to undelete an object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsHidden">IsHidden</a></td><td>
An object must be in one of three modes: normal, locked or hidden. If an object is in normal mode, then the object's layer controls visibility and selectability. If an object is locked, then the object's layer controls visibility by the object cannot be selected. If the object is hidden, it is not visible and it cannot be selected.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsInstanceDefinitionGeometry">IsInstanceDefinitionGeometry</a></td><td>
true if the object is used as part of an instance definition.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsLocked">IsLocked</a></td><td>
An object must be in one of three modes: normal, locked or hidden. If an object is in normal mode, then the object's layer controls visibility and selectability. If an object is locked, then the object's layer controls visibility by the object cannot be selected. If the object is hidden, it is not visible and it cannot be selected.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsNormal">IsNormal</a></td><td>
An object must be in one of three modes: normal, locked or hidden. If an object is in normal mode, then the object's layer controls visibility and selectability. If an object is locked, then the object's layer controls visibility by the object cannot be selected. If the object is hidden, it is not visible and it cannot be selected.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsReference">IsReference</a></td><td>
Gets a value indicating if an object is a reference object. An object from a work session reference model is a reference object and cannot be modified. An object is a reference object if, and only if, it is on a reference layer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsValid">IsValid</a></td><td>
Tests an object to see if its data members are correctly initialized.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_Name">Name</a></td><td>
Rhino objects have optional text names. More than one object in a model can have the same name and some objects may have no name.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_DocObjects_RhinoObject_NextRuntimeSerialNumber">NextRuntimeSerialNumber</a></td><td>
Gets the runtime serial number that will be assigned to the next Rhino Object that is created.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_ObjectType">ObjectType</a></td><td>
Gets the Rhino-based object type.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_RuntimeSerialNumber">RuntimeSerialNumber</a></td><td>
Gets the objects runtime serial number.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_Visible">Visible</a></td><td>
Gets the object visibility.</td></tr></table>&nbsp;
<a href="#rhinoobject-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_DocObjects_RhinoObject_CommitChanges">CommitChanges</a></td><td>
Moves changes made to this RhinoObject into the RhinoDoc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_CreateMeshes">CreateMeshes</a></td><td>
Create meshes used to render and analyze surface and polysrf objects.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_DocObjects_RhinoObject_DuplicateGeometry">DuplicateGeometry</a></td><td>
Constructs a deep (full) copy of the geometry.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_EnableCustomGrips">EnableCustomGrips</a></td><td>
Turns on/off the object's editing grips.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_EnableVisualAnalysisMode">EnableVisualAnalysisMode</a></td><td>
Used to turn analysis modes on and off.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetActiveVisualAnalysisModes">GetActiveVisualAnalysisModes</a></td><td>
Gets a list of currently enabled analysis modes for this object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetDynamicTransform">GetDynamicTransform</a></td><td>
While an object is being dynamically tranformed (dragged, rotated, ...), the current transformation can be retrieved and used for creating dynamic display.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetGrips">GetGrips</a></td><td>
Returns grips for this object If grips are enabled. If grips are not enabled, returns null.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetGroupList">GetGroupList</a></td><td>
Allocates an array of group indices of length GroupCount. If <a href="P_Rhino_DocObjects_RhinoObject_GroupCount">GroupCount</a> is 0, then this method returns null.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetHighlightedSubObjects">GetHighlightedSubObjects</a></td><td>
Gets a list of all highlighted subobjects.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetMaterial">GetMaterial</a></td><td>
Gets material that this object uses based on it's attributes and the document that the object is associated with. In the rare case that a document is not associated with this object, null will be returned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetMeshes">GetMeshes</a></td><td>
Get existing meshes used to render and analyze surface and polysrf objects.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetRenderMeshes">GetRenderMeshes</a></td><td>
Gets the render meshes of some objects.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetRenderMeshParameters">GetRenderMeshParameters</a></td><td>
Meshing parameters that this object uses for generating render meshes. If the object's attributes do not have custom meshing parameters, then the document's meshing parameters are used.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetSelectedSubObjects">GetSelectedSubObjects</a></td><td>
Get a list of all selected sub-objects.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetSubObjects">GetSubObjects</a></td><td>
Gets an array of sub-objects.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetTextureChannels">GetTextureChannels</a></td><td>
Get a list of the texture mapping channel Id's associated with object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetTextureMapping">GetTextureMapping(Int32)</a></td><td></td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetTextureMapping_1">GetTextureMapping(Int32, Transform)</a></td><td>
Get objects texture mapping</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_Highlight">Highlight</a></td><td>
Modifies the highlighting of the object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_HighlightSubObject">HighlightSubObject</a></td><td>
Highlights a subobject.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_InVisualAnalysisMode">InVisualAnalysisMode()</a></td><td>
Reports if any visual analysis mode is currently active for an object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_InVisualAnalysisMode_1">InVisualAnalysisMode(VisualAnalysisMode)</a></td><td>
Reports if a visual analysis mode is currently active for an object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_IsActiveInViewport">IsActiveInViewport</a></td><td>
Determine if this object is active in a particular viewport.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_IsHighlighted">IsHighlighted</a></td><td>
Check highlight state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_IsMeshable">IsMeshable</a></td><td>
Returns true if the object is capable of having a mesh of the specified type</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_IsSelectable">IsSelectable()</a></td><td>
Reports if an object can be selected.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_IsSelectable_1">IsSelectable(Boolean, Boolean, Boolean, Boolean)</a></td><td>
Reports if an object can be selected.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_IsSelected">IsSelected</a></td><td>
Check selection state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_IsSubObjectHighlighted">IsSubObjectHighlighted</a></td><td>
Determines if a subobject is highlighted.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_IsSubObjectSelectable">IsSubObjectSelectable</a></td><td>
Reports if a subobject can be selected.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_IsSubObjectSelected">IsSubObjectSelected</a></td><td>
Check sub-object selection state.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_MemoryEstimate">MemoryEstimate</a></td><td>
Computes an estimate of the number of bytes that this object is using in memory. Note that this is a runtime memory estimate and does not directly compare to the amount of space take up by the object when saved to a file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_MeshCount">MeshCount</a></td><td>
RhinoObjects can have several different types of meshes and different numbers of meshes. A b-rep can have a render and an analysis mesh on each face. A mesh object has a single render mesh and no analysis mesh. Curve, point, and annotation objects have no meshes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_DocObjects_RhinoObject_MeshObjects">MeshObjects(IEnumerable(RhinoObject), MeshingParameters, Mesh[], ObjectAttributes[])</a></td><td>
Mesh Rhino Objects</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_DocObjects_RhinoObject_MeshObjects_1">MeshObjects(IEnumerable(RhinoObject), MeshingParameters, Boolean, Mesh[], ObjectAttributes[])</a></td><td>
Mesh Rhino Objects</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_OnAddToDocument">OnAddToDocument</a></td><td>
This call informs an object it is about to be added to the list of active objects in the document.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_OnDeleteFromDocument">OnDeleteFromDocument</a></td><td>
This call informs an object it is about to be deleted. Some objects, like clipping planes, need to do a little extra cleanup before they are deleted.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_OnDraw">OnDraw</a></td><td>
Called when Rhino wants to draw this object</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_OnDuplicate">OnDuplicate</a></td><td>
Called when this a new instance of this object is created and copied from an existing object</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_OnPick">OnPick</a></td><td>
Called to determine if this object or some sub-portion of this object should be picked given a pick context.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_OnPicked">OnPicked</a></td><td>
Called when this object has been picked</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_OnSelectionChanged">OnSelectionChanged</a></td><td>
Called when the selection state of this object has changed</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_OnSpaceMorph">OnSpaceMorph</a></td><td>
Called when a space morph has been applied to the geometry. Currently this only works for CustomMeshObject instances</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_OnTransform">OnTransform</a></td><td>
Called when a transformation has been applied to the geometry</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_DocObjects_RhinoObject_Select">Select(Boolean)</a></td><td>
Selects an object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_Select_1">Select(Boolean, Boolean)</a></td><td>
Selects an object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_Select_2">Select(Boolean, Boolean, Boolean, Boolean, Boolean, Boolean)</a></td><td>
Selects an object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_SelectSubObject">SelectSubObject</a></td><td>
Reports if an object can be selected.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_ShortDescription">ShortDescription</a></td><td>
Gets a localized short descriptive name of the object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_UnhighlightAllSubObjects">UnhighlightAllSubObjects</a></td><td>
Removes highlighting from all subobjects.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_UnselectAllSubObjects">UnselectAllSubObjects</a></td><td>
Removes selection from all subobjects.</td></tr></table>&nbsp;
<a href="#rhinoobject-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />

## Inheritance Hierarchy<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.DocObjects.RhinoObject<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_DocObjects_AnnotationObjectBase">Rhino.DocObjects.AnnotationObjectBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_DocObjects_BrepObject">Rhino.DocObjects.BrepObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_DocObjects_ClippingPlaneObject">Rhino.DocObjects.ClippingPlaneObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_DocObjects_CurveObject">Rhino.DocObjects.CurveObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_DocObjects_DetailViewObject">Rhino.DocObjects.DetailViewObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_DocObjects_ExtrusionObject">Rhino.DocObjects.ExtrusionObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_DocObjects_GripObject">Rhino.DocObjects.GripObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_DocObjects_HatchObject">Rhino.DocObjects.HatchObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_DocObjects_InstanceObject">Rhino.DocObjects.InstanceObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_DocObjects_LightObject">Rhino.DocObjects.LightObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_DocObjects_MeshObject">Rhino.DocObjects.MeshObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_DocObjects_MorphControlObject">Rhino.DocObjects.MorphControlObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_DocObjects_PointCloudObject">Rhino.DocObjects.PointCloudObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_DocObjects_PointObject">Rhino.DocObjects.PointObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_DocObjects_SurfaceObject">Rhino.DocObjects.SurfaceObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_DocObjects_TextDotObject">Rhino.DocObjects.TextDotObject</a><br />