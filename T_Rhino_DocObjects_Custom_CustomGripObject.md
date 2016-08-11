# CustomGripObject Class
 

\[Missing <summary> documentation for "T:Rhino.DocObjects.Custom.CustomGripObject"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Rhino_DocObjects_RhinoObject">Rhino.DocObjects.RhinoObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_DocObjects_GripObject">Rhino.DocObjects.GripObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Rhino.DocObjects.Custom.CustomGripObject<br />
**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public class CustomGripObject : GripObject, 
	IDisposable
```

**VB**<br />
``` VB
Public Class CustomGripObject
	Inherits GripObject
	Implements IDisposable
```

The CustomGripObject type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Custom_CustomGripObject__ctor">CustomGripObject</a></td><td>
Initializes a new instance of the CustomGripObject class</td></tr></table>&nbsp;
<a href="#customgripobject-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_Attributes">Attributes</a></td><td>
Gets or sets the object attributes.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_GripObject_CurrentLocation">CurrentLocation</a></td><td> (Inherited from <a href="T_Rhino_DocObjects_GripObject">GripObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_Document">Document</a></td><td>
Gets the document that owns this object.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_Geometry">Geometry</a></td><td>
Gets the underlying geometry for this object. 
All rhino objects are composed of geometry and attributes.

 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_GripsOn">GripsOn</a></td><td>
Gets or sets the activation state of object default editing grips.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_GripsSelected">GripsSelected</a></td><td>
true if grips are turned on and at least one is selected.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_GroupCount">GroupCount</a></td><td>
Number of groups object belongs to.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_HasDynamicTransform">HasDynamicTransform</a></td><td>
True if the object has a dynamic transformation
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_Id">Id</a></td><td>
Every object has a Guid (globally unique identifier, also known as UUID, or universally unique identifier). The default value is Guid.Empty. 
When an object is added to a model, the value is checked. If the value is Guid.Empty, a new Guid is created. If the value is not null but it is already used by another object in the model, a new Guid is created. If the value is not Guid.Empty and it is not used by another object in the model, then that value persists. When an object is updated, by a move for example, the value of ObjectId persists.

This value is the same as the one returned by this.Attributes.ObjectId.

 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_CustomGripObject_Index">Index</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsDeletable">IsDeletable</a></td><td>
Some objects cannot be deleted, like grips on lights and annotation objects.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsDeleted">IsDeleted</a></td><td>
true if the object is deleted. Deleted objects are kept by the document for undo purposes. Call RhinoDoc.UndeleteObject to undelete an object.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsHidden">IsHidden</a></td><td>
An object must be in one of three modes: normal, locked or hidden. If an object is in normal mode, then the object's layer controls visibility and selectability. If an object is locked, then the object's layer controls visibility by the object cannot be selected. If the object is hidden, it is not visible and it cannot be selected.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsInstanceDefinitionGeometry">IsInstanceDefinitionGeometry</a></td><td>
true if the object is used as part of an instance definition.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsLocked">IsLocked</a></td><td>
An object must be in one of three modes: normal, locked or hidden. If an object is in normal mode, then the object's layer controls visibility and selectability. If an object is locked, then the object's layer controls visibility by the object cannot be selected. If the object is hidden, it is not visible and it cannot be selected.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsNormal">IsNormal</a></td><td>
An object must be in one of three modes: normal, locked or hidden. If an object is in normal mode, then the object's layer controls visibility and selectability. If an object is locked, then the object's layer controls visibility by the object cannot be selected. If the object is hidden, it is not visible and it cannot be selected.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsReference">IsReference</a></td><td>
Gets a value indicating if an object is a reference object. An object from a work session reference model is a reference object and cannot be modified. An object is a reference object if, and only if, it is on a reference layer.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_IsValid">IsValid</a></td><td>
Tests an object to see if its data members are correctly initialized.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_GripObject_Moved">Moved</a></td><td>
true if the grip has moved from OriginalLocation.
 (Inherited from <a href="T_Rhino_DocObjects_GripObject">GripObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_Name">Name</a></td><td>
Rhino objects have optional text names. More than one object in a model can have the same name and some objects may have no name.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_ObjectType">ObjectType</a></td><td>
Gets the Rhino-based object type.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_CustomGripObject_OriginalLocation">OriginalLocation</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_GripObject_OwnerId">OwnerId</a></td><td> (Inherited from <a href="T_Rhino_DocObjects_GripObject">GripObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_RuntimeSerialNumber">RuntimeSerialNumber</a></td><td>
Gets the objects runtime serial number.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_RhinoObject_Visible">Visible</a></td><td>
Gets the object visibility.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_Custom_CustomGripObject_Weight">Weight</a></td><td> (Overrides <a href="P_Rhino_DocObjects_GripObject_Weight">GripObject.Weight</a>.)</td></tr></table>&nbsp;
<a href="#customgripobject-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_DocObjects_RhinoObject_CommitChanges">CommitChanges</a></td><td>
Moves changes made to this RhinoObject into the RhinoDoc.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_CreateMeshes">CreateMeshes</a></td><td>
Create meshes used to render and analyze surface and polysrf objects.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Custom_CustomGripObject_Dispose">Dispose()</a></td><td>
Releases all resources used by the CustomGripObject</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_Custom_CustomGripObject_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the CustomGripObject and optionally releases the managed resources</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_DocObjects_RhinoObject_DuplicateGeometry">DuplicateGeometry</a></td><td>
Constructs a deep (full) copy of the geometry.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_EnableCustomGrips">EnableCustomGrips</a></td><td>
Turns on/off the object's editing grips.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_EnableVisualAnalysisMode">EnableVisualAnalysisMode</a></td><td>
Used to turn analysis modes on and off.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_Custom_CustomGripObject_Finalize">Finalize</a></td><td> (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetActiveVisualAnalysisModes">GetActiveVisualAnalysisModes</a></td><td>
Gets a list of currently enabled analysis modes for this object.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_GripObject_GetCageParameters">GetCageParameters</a></td><td>
Retrieves the 2d parameter space values of this GripObject from the cage it's associated with.
 (Inherited from <a href="T_Rhino_DocObjects_GripObject">GripObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_GripObject_GetCurveParameters">GetCurveParameters</a></td><td>
Retrieves the 2d parameter space values of this GripObject from the curve it's associated with.
 (Inherited from <a href="T_Rhino_DocObjects_GripObject">GripObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetDynamicTransform">GetDynamicTransform</a></td><td>
While an object is being dynamically tranformed (dragged, rotated, ...), the current transformation can be retrieved and used for creating dynamic display.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_GripObject_GetGripDirections">GetGripDirections</a></td><td>
Sometimes grips have directions. These directions can have any length and do not have to be orthoganal.
 (Inherited from <a href="T_Rhino_DocObjects_GripObject">GripObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetGrips">GetGrips</a></td><td>
Returns grips for this object If grips are enabled. If grips are not enabled, returns null.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetGroupList">GetGroupList</a></td><td>
Allocates an array of group indices of length GroupCount. If <a href="P_Rhino_DocObjects_RhinoObject_GroupCount">GroupCount</a> is 0, then this method returns null.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetHighlightedSubObjects">GetHighlightedSubObjects</a></td><td>
Gets a list of all highlighted subobjects.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetMaterial">GetMaterial</a></td><td>
Gets material that this object uses based on it's attributes and the document that the object is associated with. In the rare case that a document is not associated with this object, null will be returned.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetMeshes">GetMeshes</a></td><td>
Get existing meshes used to render and analyze surface and polysrf objects.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetRenderMeshParameters">GetRenderMeshParameters</a></td><td>
Meshing parameters that this object uses for generating render meshes. If the object's attributes do not have custom meshing parameters, then the document's meshing parameters are used.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetSelectedSubObjects">GetSelectedSubObjects</a></td><td>
Get a list of all selected sub-objects.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetSubObjects">GetSubObjects</a></td><td>
Gets an array of sub-objects.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_GripObject_GetSurfaceParameters">GetSurfaceParameters</a></td><td>
Retrieves the 2d parameter space values of this GripObject from the surface it's associated with.
 (Inherited from <a href="T_Rhino_DocObjects_GripObject">GripObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetTextureChannels">GetTextureChannels</a></td><td>
Get a list of the texture mapping channel Id's associated with object.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetTextureMapping">GetTextureMapping(Int32)</a></td><td>

 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_GetTextureMapping_1">GetTextureMapping(Int32, Transform)</a></td><td>
Get objects texture mapping
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_Highlight">Highlight</a></td><td>
Modifies the highlighting of the object.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_HighlightSubObject">HighlightSubObject</a></td><td>
Highlights a subobject.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_InVisualAnalysisMode">InVisualAnalysisMode()</a></td><td>
Reports if any visual analysis mode is currently active for an object.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_InVisualAnalysisMode_1">InVisualAnalysisMode(VisualAnalysisMode)</a></td><td>
Reports if a visual analysis mode is currently active for an object.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_IsActiveInViewport">IsActiveInViewport</a></td><td>
Determine if this object is active in a particular viewport.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_IsHighlighted">IsHighlighted</a></td><td>
Check highlight state.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_IsMeshable">IsMeshable</a></td><td>
Returns true if the object is capable of having a mesh of the specified type
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_IsSelectable">IsSelectable()</a></td><td>
Reports if an object can be selected.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_IsSelectable_1">IsSelectable(Boolean, Boolean, Boolean, Boolean)</a></td><td>
Reports if an object can be selected.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_IsSelected">IsSelected</a></td><td>
Check selection state.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_IsSubObjectHighlighted">IsSubObjectHighlighted</a></td><td>
Determines if a subobject is highlighted.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_IsSubObjectSelectable">IsSubObjectSelectable</a></td><td>
Reports if a subobject can be selected.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_IsSubObjectSelected">IsSubObjectSelected</a></td><td>
Check sub-object selection state.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_MemoryEstimate">MemoryEstimate</a></td><td>
Computes an estimate of the number of bytes that this object is using in memory. Note that this is a runtime memory estimate and does not directly compare to the amount of space take up by the object when saved to a file.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_MeshCount">MeshCount</a></td><td>
RhinoObjects can have several different types of meshes and different numbers of meshes. A b-rep can have a render and an analysis mesh on each face. A mesh object has a single render mesh and no analysis mesh. Curve, point, and annotation objects have no meshes.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_GripObject_Move">Move(Point3d)</a></td><td>
Moves the grip to a new location.
 (Inherited from <a href="T_Rhino_DocObjects_GripObject">GripObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_GripObject_Move_1">Move(Transform)</a></td><td>
Moves the grip to a new location.
 (Inherited from <a href="T_Rhino_DocObjects_GripObject">GripObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_GripObject_Move_2">Move(Vector3d)</a></td><td>
Moves the grip to a new location.
 (Inherited from <a href="T_Rhino_DocObjects_GripObject">GripObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_GripObject_NeighborGrip">NeighborGrip</a></td><td>
Used to get a grip's logical neighbors, like NURBS curve, suface, and cage control point grips.
 (Inherited from <a href="T_Rhino_DocObjects_GripObject">GripObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_Custom_CustomGripObject_NewLocation">NewLocation</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_OnAddToDocument">OnAddToDocument</a></td><td>
This call informs an object it is about to be added to the list of active objects in the document.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_OnDeleteFromDocument">OnDeleteFromDocument</a></td><td>
This call informs an object it is about to be deleted. Some objects, like clipping planes, need to do a little extra cleanup before they are deleted.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_OnDraw">OnDraw</a></td><td>
Called when Rhino wants to draw this object
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_OnDuplicate">OnDuplicate</a></td><td>
Called when this a new instance of this object is created and copied from an existing object
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_OnPick">OnPick</a></td><td>
Called to determine if this object or some sub-portion of this object should be picked given a pick context.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_OnPicked">OnPicked</a></td><td>
Called when this object has been picked
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_OnSelectionChanged">OnSelectionChanged</a></td><td>
Called when the selection state of this object has changed
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_OnSpaceMorph">OnSpaceMorph</a></td><td>
Called when a space morph has been applied to the geometry. Currently this only works for CustomMeshObject instances
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_OnTransform">OnTransform</a></td><td>
Called when a transformation has been applied to the geometry
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_DocObjects_RhinoObject_Select">Select(Boolean)</a></td><td>
Selects an object.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_Select_1">Select(Boolean, Boolean)</a></td><td>
Selects an object.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_Select_2">Select(Boolean, Boolean, Boolean, Boolean, Boolean, Boolean)</a></td><td>
Selects an object.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_SelectSubObject">SelectSubObject</a></td><td>
Reports if an object can be selected.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_ShortDescription">ShortDescription</a></td><td>
Gets a localized short descriptive name of the object.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_GripObject_UndoMove">UndoMove</a></td><td>
Undoes any grip moves made by calling Move.
 (Inherited from <a href="T_Rhino_DocObjects_GripObject">GripObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_UnhighlightAllSubObjects">UnhighlightAllSubObjects</a></td><td>
Removes highlighting from all subobjects.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_RhinoObject_UnselectAllSubObjects">UnselectAllSubObjects</a></td><td>
Removes selection from all subobjects.
 (Inherited from <a href="T_Rhino_DocObjects_RhinoObject">RhinoObject</a>.)</td></tr></table>&nbsp;
<a href="#customgripobject-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_DocObjects_Custom">Rhino.DocObjects.Custom Namespace</a><br />