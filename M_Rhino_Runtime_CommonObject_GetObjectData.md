# CommonObject.GetObjectData Method 
 

Populates a System.Runtime.Serialization.SerializationInfo with the data needed to serialize the target object.

**Namespace:**&nbsp;<a href="N_Rhino_Runtime">Rhino.Runtime</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: 5.1.50000.0 (5.0.20693.0)

## Syntax

**C#**<br />
``` C#
public virtual void GetObjectData(
	SerializationInfo info,
	StreamingContext context
)
```

**VB**<br />
``` VB
Public Overridable Sub GetObjectData ( 
	info As SerializationInfo,
	context As StreamingContext
)
```


#### Parameters
&nbsp;<dl><dt>info</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">System.Runtime.Serialization.SerializationInfo</a><br />The System.Runtime.Serialization.SerializationInfo to populate with data.</dd><dt>context</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_blank">System.Runtime.Serialization.StreamingContext</a><br />The destination (see System.Runtime.Serialization.StreamingContext) for this serialization.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/27cxsdk6" target="_blank">ISerializable.GetObjectData(SerializationInfo, StreamingContext)</a><br />

## See Also


#### Reference
<a href="T_Rhino_Runtime_CommonObject">CommonObject Class</a><br /><a href="N_Rhino_Runtime">Rhino.Runtime Namespace</a><br />