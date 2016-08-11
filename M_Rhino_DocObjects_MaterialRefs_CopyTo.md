# MaterialRefs.CopyTo Method 
 

Copies the elements of this dictionary to an System.Array, starting at a particular System.Array index.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects">Rhino.DocObjects</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void CopyTo(
	KeyValuePair<Guid, MaterialRef>[] array,
	int arrayIndex
)
```

**VB**<br />
``` VB
Public Sub CopyTo ( 
	array As KeyValuePair(Of Guid, MaterialRef)(),
	arrayIndex As Integer
)
```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">System.Collections.Generic.KeyValuePair</a>(<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="T_Rhino_DocObjects_MaterialRef">MaterialRef</a>)[]<br />The one-dimensional System.Array that is the destination of the elements copied from this dictionary. The System.Array must have zero-based indexing.</dd><dt>arrayIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based index in array at which copying begins.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/0efx51xw" target="_blank">ICollection(T).CopyTo(T[], Int32)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>array is null</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>arrayIndex is less than 0.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>The number of elements in the source dictionary is greater than the available space from arrayIndex to the end of the destination array.</td></tr></table>

## See Also


#### Reference
<a href="T_Rhino_DocObjects_MaterialRefs">MaterialRefs Class</a><br /><a href="N_Rhino_DocObjects">Rhino.DocObjects Namespace</a><br />