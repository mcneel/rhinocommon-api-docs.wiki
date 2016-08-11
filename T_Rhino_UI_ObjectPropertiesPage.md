# ObjectPropertiesPage Class
 

Base class used to add object property user interface panels


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.UI.ObjectPropertiesPage<br />
**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public abstract class ObjectPropertiesPage
```

**VB**<br />
``` VB
Public MustInherit Class ObjectPropertiesPage
```

The ObjectPropertiesPage type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_UI_ObjectPropertiesPage__ctor">ObjectPropertiesPage</a></td><td>
Initializes a new instance of the ObjectPropertiesPage class</td></tr></table>&nbsp;
<a href="#objectpropertiespage-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_UI_ObjectPropertiesPage_EnglishPageTitle">EnglishPageTitle</a></td><td>
English string used to describe this page</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_UI_ObjectPropertiesPage_Icon">Icon</a></td><td>
Icon to display in the object properties tab control</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_UI_ObjectPropertiesPage_LocalPageTitle">LocalPageTitle</a></td><td>
Localized page description string, returns the EnglishPageTitle by default.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_UI_ObjectPropertiesPage_PageControl">PageControl</a></td><td>
The control that represents this page. Rhino Windows supports classes that implement the IWin32Windows interface, are derived from System.Windows.FrameworkElement or Eto.Forms.Control. Mac Rhino supports controls that are derived from NSview or Eto.Forms.Control.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_UI_ObjectPropertiesPage_SelectedObjects">SelectedObjects</a></td><td>
Return a list of Rhino objects to be processed by this object properties page</td></tr></table>&nbsp;
<a href="#objectpropertiespage-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_UI_ObjectPropertiesPage_InitializeControls">InitializeControls</a></td><td>
Called on the active page after the selected objects list has changed to notify the page to initialize its content to reflect the new object list.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_UI_ObjectPropertiesPage_OnActivate">OnActivate</a></td><td>
Called when this page is activated/deactivated.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_UI_ObjectPropertiesPage_OnCreateParent">OnCreateParent</a></td><td>
Called when the parent container is initially created.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_UI_ObjectPropertiesPage_OnHelp">OnHelp</a></td><td>
Called when the F1 key or help button is pressed, override to display plug-in specific help for this page.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_UI_ObjectPropertiesPage_OnSizeParent">OnSizeParent</a></td><td>
Called when the parent containers client rectangle size has changed and the PageControl has been resized.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_UI_ObjectPropertiesPage_ShouldDisplay">ShouldDisplay</a></td><td>
Called when the selected objects list changes, return true if the object list contains one or more object the page can modify.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#objectpropertiespage-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_UI">Rhino.UI Namespace</a><br />