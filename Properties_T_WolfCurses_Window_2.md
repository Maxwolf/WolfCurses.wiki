# Window(*TCommands*, *TData*) Properties
 

The <a href="T_WolfCurses_Window_2">Window(TCommands, TData)</a> generic type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_Window_2_AcceptsInput">AcceptsInput</a></td><td>
Determines if user input is currently allowed to be typed and filled into the input buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_Window_2_CurrentForm">CurrentForm</a></td><td>
Holds the current state which this Windows is in, a Windows will cycle through available states until it is finished and then detach.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_WolfCurses_Window_2_MenuFooter">MenuFooter</a></td><td>
Similar to the header this will define some text that should go below the menu selection but before the user input field.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_WolfCurses_Window_2_MenuHeader">MenuHeader</a></td><td>
Defines the text prefix which will go above the menu, used to show any useful information the game Windows might need to at the top of menu selections.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_Window_2_ShouldRemoveMode">ShouldRemoveMode</a></td><td>
Determines if the game Windows should not be ticked if it is active but instead removed. The Windows when set to being removed will not actually be removed until the simulation attempts to tick it and realizes that this is set to true and then it will be removed.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_WolfCurses_Window_2_UserData">UserData</a></td><td>
Intended to be overridden in abstract class by generics to provide method to return object that contains all the data for parent game Windows.</td></tr></table>&nbsp;
<a href="#window(*tcommands*,-*tdata*)-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_WolfCurses_Window_2">Window(TCommands, TData) Class</a><br /><a href="N_WolfCurses">WolfCurses Namespace</a><br />