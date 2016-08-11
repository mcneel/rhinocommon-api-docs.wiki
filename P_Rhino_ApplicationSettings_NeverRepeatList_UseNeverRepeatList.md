# NeverRepeatList.UseNeverRepeatList Property 
 

Only use the list if somebody modifies it via CRhinoAppSettings::SetDontRepeatCommands(). Return value of true means CRhinoCommand don't repeat flags will be ignored and the m_dont_repeat_list will be used instead. false means the individual CRhinoCommands will determine if they are repeatable.

**Namespace:**&nbsp;<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static bool UseNeverRepeatList { get; }
```

**VB**<br />
``` VB
Public Shared ReadOnly Property UseNeverRepeatList As Boolean
	Get
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## See Also


#### Reference
<a href="T_Rhino_ApplicationSettings_NeverRepeatList">NeverRepeatList Class</a><br /><a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings Namespace</a><br />