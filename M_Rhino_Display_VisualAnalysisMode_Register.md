# VisualAnalysisMode.Register Method 
 

Registers a custom visual analysis mode for use in Rhino. It is OK to call register multiple times for a single custom analysis mode type, since subsequent register calls will notice that the type has already been registered.

**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static VisualAnalysisMode Register(
	Type customAnalysisModeType
)
```

**VB**<br />
``` VB
Public Shared Function Register ( 
	customAnalysisModeType As Type
) As VisualAnalysisMode
```


#### Parameters
&nbsp;<dl><dt>customAnalysisModeType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Must be a type that is a subclass of VisualAnalysisMode.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Display_VisualAnalysisMode">VisualAnalysisMode</a><br />An instance of registered analysis mode on success.

## See Also


#### Reference
<a href="T_Rhino_Display_VisualAnalysisMode">VisualAnalysisMode Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />