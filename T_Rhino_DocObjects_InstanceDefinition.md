# InstanceDefinition Class
 

This is the same as <a href="T_Rhino_Geometry_InstanceDefinitionGeometry">InstanceDefinitionGeometry</a>, but in a Rhino document.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.DocObjects.InstanceDefinition<br />
**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public sealed class InstanceDefinition
```

**VB**<br />
``` VB
Public NotInheritable Class InstanceDefinition
```

The InstanceDefinition type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_InstanceDefinition_ArchiveFileStatus">ArchiveFileStatus</a></td><td>
Returns the archive file status of a linked instance definition.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_InstanceDefinition_Description">Description</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_InstanceDefinition_Id">Id</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_InstanceDefinition_Index">Index</a></td><td>
Index of this instance definition in the index definition table.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_DocObjects_InstanceDefinition_IsDeleted">IsDeleted</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_Rhino_DocObjects_InstanceDefinition_IsReference">IsReference</a></td><td>
An object from a work session reference model is reference a reference object and cannot be modified. An object is a reference object if, and only if, it is on a reference layer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_InstanceDefinition_IsTenuous">IsTenuous</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_InstanceDefinition_LayerStyle">LayerStyle</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_InstanceDefinition_Name">Name</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_InstanceDefinition_ObjectCount">ObjectCount</a></td><td>
Number of objects this definition uses. This counts the objects that are used to define the geometry. This does NOT count the number of references to this instance definition.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_InstanceDefinition_SkipNestedLinkedDefinitions">SkipNestedLinkedDefinitions</a></td><td>
Controls how much geometry is read when a linked InstanceDefinition is updated.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_InstanceDefinition_SourceArchive">SourceArchive</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_InstanceDefinition_UpdateType">UpdateType</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_InstanceDefinition_Url">Url</a></td><td>
The hyperlink URL that is executed when the UrlDescription hyperlink is clicked on in the Insert and Block UI</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_DocObjects_InstanceDefinition_UrlDescription">UrlDescription</a></td><td>
The URL description displayed as a hyperlink in the Insert and Block UI</td></tr></table>&nbsp;
<a href="#instancedefinition-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_InstanceDefinition_CreatePreviewBitmap_1">CreatePreviewBitmap(DefinedViewportProjection, Size)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_InstanceDefinition_CreatePreviewBitmap">CreatePreviewBitmap(DefinedViewportProjection, DisplayMode, Size)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_InstanceDefinition_GetContainers">GetContainers</a></td><td>
Gets a list of all the InstanceDefinitions that contain a reference this InstanceDefinition.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Rhino_DocObjects_InstanceDefinition_GetObjects">GetObjects</a></td><td>
Gets an array with the objects that belong to this instance definition.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_InstanceDefinition_GetReferences">GetReferences</a></td><td>
Gets a list of the CRhinoInstanceObjects (inserts) that contains a reference this instance definition.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_InstanceDefinition_InUse">InUse</a></td><td>
Determines whether the instance definition is referenced.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_InstanceDefinition_Object">Object</a></td><td>
returns an object used as part of this definition.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_DocObjects_InstanceDefinition_UsesDefinition">UsesDefinition</a></td><td>
Determines if this instance definition contains a reference to another instance definition.</td></tr></table>&nbsp;
<a href="#instancedefinition-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />