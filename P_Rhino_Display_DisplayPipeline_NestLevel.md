# DisplayPipeline.NestLevel Property 
 

Gets the current nested viewport drawing level. This is used to know if you are currently inside the drawing of a nested viewport (detail object in Rhino). 
Nest level = 0 Drawing is occuring in a standard Rhino viewport or on the page viewport.

Nest level = 1 Drawing is occuring inside a detail view object.


**Namespace:**&nbsp;<a href="N_Rhino_Display">Rhino.Display</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int NestLevel { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property NestLevel As Integer
	Get
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## See Also


#### Reference
<a href="T_Rhino_Display_DisplayPipeline">DisplayPipeline Class</a><br /><a href="N_Rhino_Display">Rhino.Display Namespace</a><br />