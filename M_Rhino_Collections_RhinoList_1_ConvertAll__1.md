# RhinoList(*T*).ConvertAll(*TOutput*) Method 
 

Aggregates all results of a conversion function over this table into a new list.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public RhinoList<TOutput> ConvertAll<TOutput>(
	Converter<T, TOutput> converter
)

```

**VB**<br />
``` VB
Public Function ConvertAll(Of TOutput) ( 
	converter As Converter(Of T, TOutput)
) As RhinoList(Of TOutput)
```


#### Parameters
&nbsp;<dl><dt>converter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/kt456a2y" target="_blank">System.Converter</a>(<a href="T_Rhino_Collections_RhinoList_1">*T*</a>, *TOutput*)<br />A conversion function that can transform from T to TOutput.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TOutput</dt><dd>The type returned by the function.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_Collections_RhinoList_1">RhinoList</a>(*TOutput*)<br />The new list.

## See Also


#### Reference
<a href="T_Rhino_Collections_RhinoList_1">RhinoList(T) Class</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />