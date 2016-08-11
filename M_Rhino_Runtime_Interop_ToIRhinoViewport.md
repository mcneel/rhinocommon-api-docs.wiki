# Interop.ToIRhinoViewport Method 
 

Convert a Rhino.Display.Viewport to an RMA.Rhino.IRhinoViewport.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public static Object ToIRhinoViewport(
	RhinoViewport source
)
```

**VB**<br />
``` VB
Public Shared Function ToIRhinoViewport ( 
	source As RhinoViewport
) As Object
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_Rhino_Display_RhinoViewport">Rhino.Display.RhinoViewport</a><br />A RhinoCommon viewport.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />Rhino_DotNet IRhinoViewport object on success. This will be an independent copy.

## See Also


#### Reference
<a href="T_Rhino_Runtime_Interop">Interop Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />