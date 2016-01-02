# IMenuChoice(*T*) Interface
 

Defines a choice in the dynamic action selection system for a given game Windows. This is intended to be used by a wrapper for menu choices that aggregates all of the possible actions a given game Windows can make while it is active in the simulation.

**Namespace:**&nbsp;<a href="N_WolfCurses_Menu">WolfCurses.Menu</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public interface IMenuChoice<T>
where T : struct, new(), IComparable, IFormattable, IConvertible

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "T:WolfCurses.Menu.IMenuChoice`1"\]</dd></dl>&nbsp;
The IMenuChoice(T) type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_Menu_IMenuChoice_1_Action">Action</a></td><td>
Gets or sets the action.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_Menu_IMenuChoice_1_Command">Command</a></td><td>
Gets or sets the command.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_WolfCurses_Menu_IMenuChoice_1_Description">Description</a></td><td>
Gets or sets the description.</td></tr></table>&nbsp;
<a href="#imenuchoice(*t*)-interface">Back to Top</a>

## Version Information


#### Wolf Curses
Supported in: 0.1<br />

## See Also


#### Reference
<a href="N_WolfCurses_Menu">WolfCurses.Menu Namespace</a><br />