# Rhino.Commands Namespace
 

\[Missing <summary> documentation for "N:Rhino.Commands"\]


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Commands_Command">Command</a></td><td>
Defines a base class for all commands. This class is abstract.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Commands_CommandEventArgs">CommandEventArgs</a></td><td /></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Commands_CommandStyleAttribute">CommandStyleAttribute</a></td><td>
Decorates <a href="T_Rhino_Commands_Command">commands</a> to provide styles.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Commands_CustomUndoEventArgs">CustomUndoEventArgs</a></td><td>
Argument package that is passed to a custom undo delegate</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Commands_MostRecentCommandDescription">MostRecentCommandDescription</a></td><td>
Stores the macro and display string of the most recent command.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Commands_SelCommand">SelCommand</a></td><td>
For adding nestable selection commands that work like the native Rhino SelCrv command, derive your command from SelCommand and override the virtual SelFilter function.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Commands_TransformCommand">TransformCommand</a></td><td /></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_Rhino_Commands_UndoRedoEventArgs">UndoRedoEventArgs</a></td><td /></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Commands_Result">Result</a></td><td>
Defines enumerated constant values for several command result types.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Commands_RunMode">RunMode</a></td><td>
Provides enumerated constants for a command running mode. This is currently interactive or scripted.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_Rhino_Commands_Style">Style</a></td><td>
Defines bitwise mask flags for different styles of commands, such as <a href="T_Rhino_Commands_Style">Hidden</a> or <a href="T_Rhino_Commands_Style">DoNotRepeat</a>.</td></tr></table>&nbsp;
