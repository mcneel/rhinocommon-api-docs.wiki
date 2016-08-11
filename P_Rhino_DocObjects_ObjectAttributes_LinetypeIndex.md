# ObjectAttributes.LinetypeIndex Property 
 

Gets or sets the linetype index. 
Linetype definitions in an OpenNURBS model are stored in a linetype table. The linetype table is conceptually an array of ON_Linetype classes. Every OpenNURBS object in a model references some linetype. The object's linetype is specified by zero based indicies into the ON_Linetype array.

Index 0 is reserved for continuous linetype (no pattern).


**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public int LinetypeIndex { get; set; }
```

**VB**<br />
``` VB
Public Property LinetypeIndex As Integer
	Get
	Set
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_ObjectAttributes">ObjectAttributes Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />