# Command Class
 

Defines a base class for all commands. This class is abstract.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Commands.Command<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_Commands_SelCommand">Rhino.Commands.SelCommand</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Rhino_Commands_TransformCommand">Rhino.Commands.TransformCommand</a><br />
**Namespace:**&nbsp;<a href="N_Rhino_Commands">Rhino.Commands</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public abstract class Command
```

**VB**<br />
``` VB
Public MustInherit Class Command
```

The Command type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Commands_Command__ctor">Command</a></td><td>
Default protected constructor. It only allows instantiation through subclassing.</td></tr></table>&nbsp;
<a href="#command-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_Rhino_Commands_Command_CommandContextHelpUrl">CommandContextHelpUrl</a></td><td>
Gets the URL of the command contextual help. This is usually a location of a local CHM file. 
The default implementation return an empty string.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Commands_Command_EnglishName">EnglishName</a></td><td>
Gets the name of the command. This method is abstract.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Commands_Command_Id">Id</a></td><td>
Gets the unique ID of this command. It is best to use a Guid attribute for each custom derived command class since this will keep the id consistent between sessions of Rhino <a href="http://msdn2.microsoft.com/en-us/library/3zszt3c4" target="_blank">GuidAttribute</a></td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Commands_Command_LastCommandId">LastCommandId</a></td><td>
Gets the ID of the last commands.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_Commands_Command_LastCommandResult">LastCommandResult</a></td><td>
Gets the result code of the last command.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Commands_Command_LocalName">LocalName</a></td><td>
Gets the local name of the command.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Commands_Command_PlugIn">PlugIn</a></td><td>
Gets the plug-in where this commands is placed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Commands_Command_Settings">Settings</a></td><td>
Gets the settings of the command.</td></tr></table>&nbsp;
<a href="#command-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Commands_Command_DisplayHelp">DisplayHelp</a></td><td>
Displays help for a command.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Commands_Command_GetCommandNames">GetCommandNames</a></td><td>
Gets list of command names in Rhino. This list does not include Test, Alpha, or System commands.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Commands_Command_GetCommandStack">GetCommandStack</a></td><td>
Determines if Rhino is currently running a command. Because Rhino allow for transparent commands (commands that can be run from inside of other commands), this method returns the total ids of active commands.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Commands_Command_GetMostRecentCommands">GetMostRecentCommands</a></td><td>
Gets an array of most recent command descriptions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Commands_Command_InCommand">InCommand</a></td><td>
Determines if Rhino is currently running a command.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Commands_Command_InScriptRunnerCommand">InScriptRunnerCommand</a></td><td>
This is a low level tool to determine if Rhino is currently running a script running command like "ReadCommandFile" or the RhinoScript plug-in's "RunScript".</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Commands_Command_IsCommand">IsCommand</a></td><td>
Determines is a string is a command.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Commands_Command_IsValidCommandName">IsValidCommandName</a></td><td>
Determines if a string is a valid command name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Commands_Command_LookupCommandId">LookupCommandId</a></td><td>
Returns the ID of a command.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Commands_Command_LookupCommandName">LookupCommandName</a></td><td>
Returns the command name given a command ID.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Commands_Command_OnHelp">OnHelp</a></td><td>
Is called when the user needs assistance with this command.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Commands_Command_ReplayHistory">ReplayHistory</a></td><td>
Repeats an operation of a command. 
In order to make this function work, you will likely need to grab the Result property that gives the list of input objects. Then, you will be able to replace these inputs by using one of the UpdateToX() methods of the ReplayHistoryResult.

You should NOT use any document AddX() or ReplaceX() functions, as they will break history.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Commands_Command_RunCommand">RunCommand</a></td><td>
Executes the command.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#command-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_Commands_Command_BeginCommand">BeginCommand</a></td><td>
Called just before command.RunCommand().</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_Commands_Command_EndCommand">EndCommand</a></td><td>
Called immediately after command.RunCommand().</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_Rhino_Commands_Command_UndoRedo">UndoRedo</a></td><td>
Used to monitor Rhino's built in undo/redo support.</td></tr></table>&nbsp;
<a href="#command-class">Back to Top</a>

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Commands">Rhino.Commands Namespace</a><br />