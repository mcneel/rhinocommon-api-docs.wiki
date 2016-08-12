# TransformCommand Class
 

\[Missing <summary> documentation for "T:Rhino.Commands.TransformCommand"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Rhino_Commands_Command">Rhino.Commands.Command</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Rhino.Commands.TransformCommand<br />
**Namespace:**&nbsp;<a href="N_Rhino_Commands">Rhino.Commands</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public abstract class TransformCommand : Command
```

**VB**<br />
``` VB
Public MustInherit Class TransformCommand
	Inherits Command
```

The TransformCommand type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Commands_TransformCommand__ctor">TransformCommand</a></td><td>
Initializes a new instance of the TransformCommand class</td></tr></table>&nbsp;
<a href="#transformcommand-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_Rhino_Commands_Command_CommandContextHelpUrl">CommandContextHelpUrl</a></td><td>
Gets the URL of the command contextual help. This is usually a location of a local CHM file. 
The default implementation return an empty string.

 (Inherited from <a href="T_Rhino_Commands_Command">Command</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Commands_Command_EnglishName">EnglishName</a></td><td>
Gets the name of the command. This method is abstract.
 (Inherited from <a href="T_Rhino_Commands_Command">Command</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Commands_Command_Id">Id</a></td><td>
Gets the unique ID of this command. It is best to use a Guid attribute for each custom derived command class since this will keep the id consistent between sessions of Rhino <a href="http://msdn2.microsoft.com/en-us/library/3zszt3c4" target="_blank">GuidAttribute</a>
 (Inherited from <a href="T_Rhino_Commands_Command">Command</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Commands_Command_LocalName">LocalName</a></td><td>
Gets the local name of the command.
 (Inherited from <a href="T_Rhino_Commands_Command">Command</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Commands_Command_PlugIn">PlugIn</a></td><td>
Gets the plug-in where this commands is placed.
 (Inherited from <a href="T_Rhino_Commands_Command">Command</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Commands_Command_Settings">Settings</a></td><td>
Gets the settings of the command.
 (Inherited from <a href="T_Rhino_Commands_Command">Command</a>.)</td></tr></table>&nbsp;
<a href="#transformcommand-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Commands_TransformCommand_DuplicateObjects">DuplicateObjects</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Commands_Command_OnHelp">OnHelp</a></td><td>
Is called when the user needs assistance with this command.
 (Inherited from <a href="T_Rhino_Commands_Command">Command</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Commands_Command_ReplayHistory">ReplayHistory</a></td><td>
Repeats an operation of a command. 
In order to make this function work, you will likely need to grab the Result property that gives the list of input objects. Then, you will be able to replace these inputs by using one of the UpdateToX() methods of the ReplayHistoryResult.

You should NOT use any document AddX() or ReplaceX() functions, as they will break history.

 (Inherited from <a href="T_Rhino_Commands_Command">Command</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Commands_TransformCommand_ResetGrips">ResetGrips</a></td><td>
Sets dynamic grip locations back to starting grip locations. This makes things like the Copy command work when grips are "copied".</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Commands_Command_RunCommand">RunCommand</a></td><td>
Executes the command.
 (Inherited from <a href="T_Rhino_Commands_Command">Command</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Commands_TransformCommand_SelectObjects">SelectObjects(String, TransformObjectList)</a></td><td>
Selects objects within the command.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Commands_TransformCommand_SelectObjects_1">SelectObjects(String, ObjectType, TransformObjectList)</a></td><td>
Selects objects within the command.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Commands_TransformCommand_TransformObjects">TransformObjects</a></td><td /></tr></table>&nbsp;
<a href="#transformcommand-class">Back to Top</a>

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Commands">Rhino.Commands Namespace</a><br />