# CommandAliasList Class
 

Contains static methods and properties to access command aliases.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.ApplicationSettings.CommandAliasList<br />
**Namespace:**&nbsp;<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static class CommandAliasList
```

**VB**<br />
``` VB
Public NotInheritable Class CommandAliasList
```

The CommandAliasList type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_CommandAliasList_Count">Count</a></td><td>
Returns the number of command alias in Rhino.</td></tr></table>&nbsp;
<a href="#commandaliaslist-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_CommandAliasList_Add">Add</a></td><td>
Adds a new command alias to Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_CommandAliasList_Clear">Clear</a></td><td>
Removes all aliases from the list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_CommandAliasList_Delete">Delete</a></td><td>
Deletes an existing command alias from Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_CommandAliasList_GetDefaults">GetDefaults</a></td><td>
Constructs a dictionary containing as keys the default names and as value the default macro. 
The returned dicionary contains a copy of the settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_CommandAliasList_GetMacro">GetMacro</a></td><td>
Returns the macro of a command alias.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_CommandAliasList_GetNames">GetNames</a></td><td>
Returns a list of command alias names.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_CommandAliasList_IsAlias">IsAlias</a></td><td>
Verifies that a command alias exists in Rhino.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_CommandAliasList_IsDefault">IsDefault</a></td><td>
Computes a value indicating if the current alias list is the same as the default alias list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_CommandAliasList_SetMacro">SetMacro</a></td><td>
Modifies the macro of a command alias.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_CommandAliasList_ToDictionary">ToDictionary</a></td><td>
Constructs a new dictionary that contains: as keys all names and as values all macros. 
Modifications to this dictionary do not affect any Rhino command alias.</td></tr></table>&nbsp;
<a href="#commandaliaslist-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings Namespace</a><br />