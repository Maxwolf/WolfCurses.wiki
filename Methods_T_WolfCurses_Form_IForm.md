# IForm Methods
 

The <a href="T_WolfCurses_Form_IForm">IForm</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xh5ks3b3" target="_blank">Compare</a></td><td>
Compares two objects and returns a value indicating whether one is less than, equal to, or greater than the other.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a>(<a href="T_WolfCurses_Form_IForm">IForm</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/43hc6wht" target="_blank">CompareTo</a></td><td>
Compares the current object with another object of the same type.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(<a href="T_WolfCurses_Form_IForm">IForm</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_IForm_OnFormActivate">OnFormActivate</a></td><td>
Fired when the window is activated and or refocused after another window was removed from being on-top of it. Useful for re-initializing form data after something like a random event runs which might kill people or alter the vehicle inventory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_IForm_OnFormPostCreate">OnFormPostCreate</a></td><td>
Fired after the state has been completely attached to the simulation letting the state know it can browse the user data and other properties below it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_IForm_OnInputBufferReturned">OnInputBufferReturned</a></td><td>
Fired when the game Windows current state is not null and input buffer does not match any known command.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_Form_IForm_OnRenderForm">OnRenderForm</a></td><td>
Returns a text only representation of the current game Windows state. Could be a statement, information, question waiting input, etc.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_ITick_OnTick">OnTick</a></td><td>
Called when the simulation is ticked by underlying operating system, game engine, or potato. Each of these system ticks is called at unpredictable rates, however if not a system tick that means the simulation has processed enough of them to fire off event for fixed interval that is set in the core simulation by constant in milliseconds.
 (Inherited from <a href="T_WolfCurses_ITick">ITick</a>.)</td></tr></table>&nbsp;
<a href="#iform-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_WolfCurses_Form_IForm">IForm Interface</a><br /><a href="N_WolfCurses_Form">WolfCurses.Form Namespace</a><br />