# RenderSettings.Dispose Method (Boolean)
 

For derived class implementers. 
This method is called with argument true when class user calls Dispose(), while with argument false when the Garbage Collector invokes the finalizer, or Finalize() method.

You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.

Also, you must call the base virtual method within your overriding method.


**Namespace:**&nbsp;<a href="N_Rhino_Render">Rhino.Render</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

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

## Version Information


####  
Supported in: 5D58w<br />

## See Also


#### Reference
<a href="T_Rhino_Render_RenderSettings">RenderSettings Class</a><br /><a href="Overload_Rhino_Render_RenderSettings_Dispose">Dispose Overload</a><br /><a href="N_Rhino_Render">Rhino.Render Namespace</a><br />