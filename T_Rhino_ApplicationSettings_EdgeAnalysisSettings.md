# EdgeAnalysisSettings Class
 

Contains static methods and properties to modify the visitbility of edges in edge-related commands.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.ApplicationSettings.EdgeAnalysisSettings<br />
**Namespace:**&nbsp;<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static class EdgeAnalysisSettings
```

**VB**<br />
``` VB
Public NotInheritable Class EdgeAnalysisSettings
```

The EdgeAnalysisSettings type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_EdgeAnalysisSettings_ShowEdgeColor">ShowEdgeColor</a></td><td>
Gets or sets a color used to enhance display edges in commands like _ShowEdges and _ShowNakedEdges.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Rhino_ApplicationSettings_EdgeAnalysisSettings_ShowEdges">ShowEdges</a></td><td>
Gets or sets a value referring to the group of edges that are targeted. 
0 = all.

1 = naked.

2 = non-manifold.</td></tr></table>&nbsp;
<a href="#edgeanalysissettings-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_EdgeAnalysisSettings_GetCurrentState">GetCurrentState</a></td><td>
Gets the current settings of the application.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_EdgeAnalysisSettings_GetDefaultState">GetDefaultState</a></td><td>
Gets the factory settings of the application.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_EdgeAnalysisSettings_RestoreDefaults">RestoreDefaults</a></td><td>
Commits the default settings as the current settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_ApplicationSettings_EdgeAnalysisSettings_UpdateFromState">UpdateFromState</a></td><td>
Sets all settings to a particular defined joined state.</td></tr></table>&nbsp;
<a href="#edgeanalysissettings-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Rhino_ApplicationSettings">Rhino.ApplicationSettings Namespace</a><br />