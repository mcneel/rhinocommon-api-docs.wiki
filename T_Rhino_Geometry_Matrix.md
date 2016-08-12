# Matrix Class
 

Represents an arbitrarily sized matrix of <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>-precision floating point numbers. If you are working with a 4x4 matrix, then you may want to use the <a href="T_Rhino_Geometry_Transform">Transform</a> class instead.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Rhino.Geometry.Matrix<br />
**Namespace:**&nbsp;<a href="N_Rhino_Geometry">Rhino.Geometry</a><br />**Assembly:**&nbsp;RhinoCommon (in RhinoCommon.dll) Version: Rhino 6.0

## Syntax

**C#**<br />
``` C#
public class Matrix : IDisposable
```

**VB**<br />
``` VB
Public Class Matrix
	Implements IDisposable
```

The Matrix type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Matrix__ctor">Matrix(Transform)</a></td><td>
Initializes a new instance of the matrix based on a 4x4 matrix <a href="T_Rhino_Geometry_Transform">Transform</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Matrix__ctor_1">Matrix(Int32, Int32)</a></td><td>
Initializes a new instance of the matrix.</td></tr></table>&nbsp;
<a href="#matrix-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Matrix_ColumnCount">ColumnCount</a></td><td>
Gets the amount of columns.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Matrix_IsColumnOrthogonal">IsColumnOrthogonal</a></td><td>
Gets a value indicating whether the matrix is column orthogonal.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Matrix_IsColumnOrthoNormal">IsColumnOrthoNormal</a></td><td>
Gets a value indicating whether the matrix is column orthonormal.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Matrix_IsRowOrthogonal">IsRowOrthogonal</a></td><td>
Gets a value indicating whether the matrix is row orthogonal.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Matrix_IsRowOrthoNormal">IsRowOrthoNormal</a></td><td>
Gets a value indicating whether the matrix is row orthonormal.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Matrix_IsSquare">IsSquare</a></td><td>
Gets a value indicating whether this matrix has the same number of rows and columns. 0x0 matrices are not considered square.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Matrix_IsValid">IsValid</a></td><td>
Gets a value indicating whether this matrix is valid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Matrix_Item">Item</a></td><td>
Gets or sets the matrix value at the given row and column indixes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Rhino_Geometry_Matrix_RowCount">RowCount</a></td><td>
Gets the amount of rows.</td></tr></table>&nbsp;
<a href="#matrix-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Matrix_BackSolve">BackSolve</a></td><td>
Solves M*x=b where M is upper triangular with a unit diagonal and b is a column of values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Matrix_BackSolvePoints">BackSolvePoints</a></td><td>
Solves M*x=b where M is upper triangular with a unit diagonal and b is a column of 3d points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Matrix_Dispose">Dispose()</a></td><td>
Actively reclaims unmanaged resources that this instance uses.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Geometry_Matrix_Dispose_1">Dispose(Boolean)</a></td><td>
For derived class implementers. 
This method is called with argument true when class user calls Dispose(), while with argument false when the Garbage Collector invokes the finalizer, or Finalize() method.

You must reclaim all used unmanaged resources in both cases, and can use this chance to call Dispose on disposable fields if the argument is true.

Also, you must call the base virtual method within your overriding method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Matrix_Duplicate">Duplicate</a></td><td>
Create a duplicate of this matrix.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Rhino_Geometry_Matrix_Finalize">Finalize</a></td><td>
Passively reclaims unmanaged resources when the class user did not explicitly call Dispose().
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Matrix_GetHashCode">GetHashCode</a></td><td>
Gets the hash code for this matrix. The hash code will change when the matrix changes so you cannot change matrices while they are stored in hash tables.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Matrix_Invert">Invert</a></td><td>
Modifies this matrix to become its own inverse. 
Matrix might be non-invertible (singular) and the return value will be false.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Matrix_RowReduce">RowReduce(Double, Point3d[], Double)</a></td><td>
Row reduces a matrix as the first step in solving M*X=b where b is a column of 3d points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Matrix_RowReduce_1">RowReduce(Double, Double, Double)</a></td><td>
Row reduces a matrix to calculate rank and determinant.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Matrix_RowReduce_2">RowReduce(Double, Double[], Double)</a></td><td>
Row reduces a matrix as the first step in solving M*X=b where b is a column of values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Matrix_Scale">Scale</a></td><td>
Modifies the current matrix by multiplying its values by a number.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Matrix_SetDiagonal">SetDiagonal</a></td><td>
Sets diagonal value and zeros off all non-diagonal values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Matrix_SwapColumns">SwapColumns</a></td><td>
Exchanges two columns.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Matrix_SwapRows">SwapRows</a></td><td>
Exchanges two rows.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Matrix_Transpose">Transpose</a></td><td>
Modifies this matrix to be its transpose. 
This is like swapping rows with columns.

http://en.wikipedia.org/wiki/Transpose</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Rhino_Geometry_Matrix_Zero">Zero</a></td><td>
Sets all values inside the matrix to zero.</td></tr></table>&nbsp;
<a href="#matrix-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Matrix_op_Addition">Addition</a></td><td>
Adds two matrices and returns a new sum matrix.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_Geometry_Matrix_op_Multiply">Multiply</a></td><td>
Multiplies two matrices and returns a new product matrix.</td></tr></table>&nbsp;
<a href="#matrix-class">Back to Top</a>

## Version Information


####  
Supported in: 6.0.16224.21491, 5D58w<br />

## See Also


#### Reference
<a href="N_Rhino_Geometry">Rhino.Geometry Namespace</a><br />