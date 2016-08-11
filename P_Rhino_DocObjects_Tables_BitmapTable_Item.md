# BitmapTable.Item Property 
 

Conceptually, the bitmap table is an array of bitmaps. The operator[] can be used to get individual bitmaps.

**Namespace:**&nbsp;<a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public BitmapEntry this[
	int index
] { get; }
```

**VB**<br />
``` VB
Public ReadOnly Default Property Item ( 
	index As Integer
) As BitmapEntry
	Get
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />zero based array index.</dd></dl>

#### Return Value
Type: <a href="T_Rhino_DocObjects_BitmapEntry">BitmapEntry</a><br />Reference to the bitmap. If index is out of range, then null is returned. Note that this reference may become invalid after AddBitmap() is called.

## See Also


#### Reference
<a href="T_Rhino_DocObjects_Tables_BitmapTable">BitmapTable Class</a><br /><a href="N_Rhino_DocObjects_Tables">Rhino.DocObjects.Tables Namespace</a><br />