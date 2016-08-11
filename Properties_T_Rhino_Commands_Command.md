# Command Properties
 

The <a href="T_Rhino_Commands_Command">Command</a> type exposes the following members.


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
<a href="#command-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_Commands_Command">Command Class</a><br /><a href="N_Rhino_Commands">Rhino.Commands Namespace</a><br />