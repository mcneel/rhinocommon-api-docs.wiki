# RhinoList(*T*).Sort Method (IComparer(*T*))
 

Sorts the elements in the entire list using the specified System.Comparison(T)

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void Sort(
	IComparer<T> comparer
)
```

**VB**<br />
``` VB
Public Sub Sort ( 
	comparer As IComparer(Of T)
)
```


#### Parameters
&nbsp;<dl><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">System.Collections.Generic.IComparer</a>(<a href="T_Rhino_Collections_RhinoList_1">*T*</a>)<br />The IComparer(T) implementation to use when comparing elements, or a null reference (Nothing in Visual Basic) to use the default comparer Comparer(T).Default.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Collections_RhinoList_1">RhinoList(T) Class</a><br /><a href="Overload_Rhino_Collections_RhinoList_1_Sort">Sort Overload</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />