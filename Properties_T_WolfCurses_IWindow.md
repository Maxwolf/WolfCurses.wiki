# IWindow Properties
 

The <a href="T_WolfCurses_IWindow">IWindow</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_IWindow_AcceptsInput">AcceptsInput</a></td><td>
Determines if user input is currently allowed to be typed and filled into the input buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_IWindow_CurrentForm">CurrentForm</a></td><td>
Holds the current state which this Windows is in, a Windows will cycle through available states until it is finished and then detach.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_IWindow_ShouldRemoveMode">ShouldRemoveMode</a></td><td>
Determines if the game Windows should not be ticked if it is active but instead removed. The Windows when set to being removed will not actually be removed until the simulation attempts to tick it and realizes that this is set to true and then it will be removed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_IWindow_UserData">UserData</a></td><td>
Intended to be overridden in abstract class by generics to provide method to return object that contains all the data for parent game Windows.</td></tr></table>&nbsp;
<a href="#iwindow-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_WolfCurses_IWindow">IWindow Interface</a><br /><a href="N_WolfCurses">WolfCurses Namespace</a><br />