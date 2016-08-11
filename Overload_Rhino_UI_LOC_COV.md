# LOC.COV Method 
 


## Overload List
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_UI_LOC_COV">COV(String)</a></td><td>
Command option name strings that need to be localized should call this function. The COV function doesn't actually do anything but return the original string. The LocalizationProcessor application walks through the source code of a project and looks for LOC.COV. The function is then replaced with a call to Localization.LocalizeCommandOptionValue using a unique context ID.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Rhino_UI_LOC_COV_1">COV(String, Object)</a></td><td>
Command option name strings that need to be localized should call this function. The COV function doesn't actually do anything but return the original string. The LocalizationProcessor application walks through the source code of a project and looks for LOC.COV. The function is then replaced with a call to Localization.LocalizeCommandOptionValue using a unique context ID.</td></tr></table>&nbsp;
<a href="#loc.cov-method">Back to Top</a>

## See Also


#### Reference
<a href="T_Rhino_UI_LOC">LOC Class</a><br /><a href="N_Rhino_UI">Rhino.UI Namespace</a><br />