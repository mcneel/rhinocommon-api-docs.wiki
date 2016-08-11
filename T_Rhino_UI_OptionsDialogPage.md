# OptionsDialogPage Class
 

\[Missing <summary> documentation for "T:Rhino.UI.OptionsDialogPage"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Rhino_UI_StackedDialogPage">Rhino.UI.StackedDialogPage</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Rhino.UI.OptionsDialogPage<br />
**Namespace:**&nbsp;<a href="N_Rhino_UI">Rhino.UI</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public abstract class OptionsDialogPage : StackedDialogPage
```

**VB**<br />
``` VB
Public MustInherit Class OptionsDialogPage
	Inherits StackedDialogPage
```

The OptionsDialogPage type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_UI_OptionsDialogPage__ctor">OptionsDialogPage</a></td><td>
Initializes a new instance of the OptionsDialogPage class</td></tr></table>&nbsp;
<a href="#optionsdialogpage-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_UI_StackedDialogPage_Children">Children</a></td><td>
List of child (sub) pages of this page
 (Inherited from <a href="T_Rhino_UI_StackedDialogPage">StackedDialogPage</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_UI_StackedDialogPage_EnglishPageTitle">EnglishPageTitle</a></td><td>
English string used when scripting this page and a user prefixes a command option with "_"
 (Inherited from <a href="T_Rhino_UI_StackedDialogPage">StackedDialogPage</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_UI_StackedDialogPage_HasChildren">HasChildren</a></td><td>
Will be true if this page contains sub pages.
 (Inherited from <a href="T_Rhino_UI_StackedDialogPage">StackedDialogPage</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_UI_StackedDialogPage_LocalPageTitle">LocalPageTitle</a></td><td>
Localized page title that will appear on a tab or other page navigation control. This is also uses as a command line option when scripting this page.
 (Inherited from <a href="T_Rhino_UI_StackedDialogPage">StackedDialogPage</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_UI_StackedDialogPage_PageControl">PageControl</a></td><td>
Return the control that represents this page. Rhino Windows supports classes that implement the IWin32Windows interface or are derived from some form of System.Windows.FrameworkElement or Eto.Forms.Control. Mac Rhino supports controls that are derived from NSview or Eto.Forms.Control.
 (Inherited from <a href="T_Rhino_UI_StackedDialogPage">StackedDialogPage</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_UI_StackedDialogPage_PageImage">PageImage</a></td><td>
Optionally override to provide a image to display in the Mac Rhino UI
 (Inherited from <a href="T_Rhino_UI_StackedDialogPage">StackedDialogPage</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_UI_StackedDialogPage_ShowDefaultsButton">ShowDefaultsButton</a></td><td>
Called when this page is activated.
 (Inherited from <a href="T_Rhino_UI_StackedDialogPage">StackedDialogPage</a>.)</td></tr></table>&nbsp;
<a href="#optionsdialogpage-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_UI_StackedDialogPage_OnActivate">OnActivate</a></td><td>
Called when this page is activated/deactivated.
 (Inherited from <a href="T_Rhino_UI_StackedDialogPage">StackedDialogPage</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_UI_StackedDialogPage_OnApply">OnApply</a></td><td>
Called when stacked dialog OK button is pressed.
 (Inherited from <a href="T_Rhino_UI_StackedDialogPage">StackedDialogPage</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_UI_StackedDialogPage_OnCancel">OnCancel</a></td><td>
Called when stacked dialog Cancel button is pressed.
 (Inherited from <a href="T_Rhino_UI_StackedDialogPage">StackedDialogPage</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_UI_StackedDialogPage_OnCreateParent">OnCreateParent</a></td><td>
Called when the parent window has been created on Windows platforms only.
 (Inherited from <a href="T_Rhino_UI_StackedDialogPage">StackedDialogPage</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_UI_StackedDialogPage_OnDefaults">OnDefaults</a></td><td>
Called when stacked dialog Defaults button is pressed (see ShowDefaultsButton).
 (Inherited from <a href="T_Rhino_UI_StackedDialogPage">StackedDialogPage</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_UI_StackedDialogPage_OnHelp">OnHelp</a></td><td>
Called when the parent dialog requests help for this page.
 (Inherited from <a href="T_Rhino_UI_StackedDialogPage">StackedDialogPage</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_UI_StackedDialogPage_OnSizeParent">OnSizeParent</a></td><td>
Called when the parent window has been resized
 (Inherited from <a href="T_Rhino_UI_StackedDialogPage">StackedDialogPage</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_UI_OptionsDialogPage_RunScript">RunScript</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#optionsdialogpage-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_UI">Rhino.UI Namespace</a><br />