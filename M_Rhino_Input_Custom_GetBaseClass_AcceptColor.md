# GetBaseClass.AcceptColor Method 
 

If you want to allow the user to be able to type in a color r,g,b or name during GetPoint.Get(), GetObject::GetObjects(), etc., then call AcceptColor(true) before calling GetPoint()/GetObject(). If the user chooses to type in a color, then the result code GetResult.Color is returned and you can use RhinoGet.Color() to get the value of the color. If the get accepts points, then the user will not be able to type in r,g,b colors but will be able to type color names.

**Namespace:**&nbsp;<a href="N_Rhino_Input_Custom">Rhino.Input.Custom</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public void AcceptColor(
	bool enable
)
```

**VB**<br />
``` VB
Public Sub AcceptColor ( 
	enable As Boolean
)
```


#### Parameters
&nbsp;<dl><dt>enable</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if user is able to type a color.</dd></dl>

## See Also


#### Reference
<a href="T_Rhino_Input_Custom_GetBaseClass">GetBaseClass Class</a><br /><a href="N_Rhino_Input_Custom">Rhino.Input.Custom Namespace</a><br />