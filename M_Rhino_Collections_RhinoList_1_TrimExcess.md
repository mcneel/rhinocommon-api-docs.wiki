# RhinoList(*T*).TrimExcess Method 
 

Sets the capacity to the actual number of elements in the List, if that number is less than a threshold value.

**Namespace:**&nbsp;<a href="N_Rhino_Collections">Rhino.Collections</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void TrimExcess()
```

**VB**<br />
``` VB
Public Sub TrimExcess
```


## Remarks
This function differs from the DotNET implementation of List<T> since that one only trims the excess if the excess exceeds 10% of the list length.

## See Also


#### Reference
<a href="T_Rhino_Collections_RhinoList_1">RhinoList(T) Class</a><br /><a href="N_Rhino_Collections">Rhino.Collections Namespace</a><br />