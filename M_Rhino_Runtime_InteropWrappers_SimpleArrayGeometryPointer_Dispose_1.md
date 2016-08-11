# SimpleArrayGeometryPointer.Dispose Method (Boolean)
 

For derived class implementers. 
This method is called with argument true when class user calls Dispose(), while with argument false when the Garbage Collector invokes the finalizer, or Finalize() method.

You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.

Also, you must call the base virtual method within your overriding method.


**Namespace:**&nbsp;<a href="N_Rhino_Runtime_InteropWrappers">Rhino.Runtime.InteropWrappers</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
protected virtual void Dispose(
	bool disposing
)
```

**VB**<br />
``` VB
Protected Overridable Sub Dispose ( 
	disposing As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>disposing</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the call comes from the Dispose() method; false if it comes from the Garbage Collector finalizer.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Runtime_InteropWrappers_SimpleArrayGeometryPointer">SimpleArrayGeometryPointer Class</a><br /><a href="Overload_Rhino_Runtime_InteropWrappers_SimpleArrayGeometryPointer_Dispose">Dispose Overload</a><br /><a href="N_Rhino_Runtime_InteropWrappers">Rhino.Runtime.InteropWrappers Namespace</a><br />