# IModule Methods
 

The <a href="T_WolfCurses_IModule">IModule</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_IModule_Destroy">Destroy</a></td><td>
Fired when the simulation is closing and needs to clear out any data structures that it created so the program can exit cleanly.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_WolfCurses_ITick_OnTick">OnTick</a></td><td>
Called when the simulation is ticked by underlying operating system, game engine, or potato. Each of these system ticks is called at unpredictable rates, however if not a system tick that means the simulation has processed enough of them to fire off event for fixed interval that is set in the core simulation by constant in milliseconds.
 (Inherited from <a href="T_WolfCurses_ITick">ITick</a>.)</td></tr></table>&nbsp;
<a href="#imodule-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_WolfCurses_IModule">IModule Interface</a><br /><a href="N_WolfCurses">WolfCurses Namespace</a><br />