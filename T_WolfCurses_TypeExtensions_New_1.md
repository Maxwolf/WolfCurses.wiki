# TypeExtensions.New(*T*) Class
 

Create expression is effectively cached and incurs penalty only the first time the type is loaded. Will handle value types too in an efficient manner.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;WolfCurses.TypeExtensions.New(T)<br />
**Namespace:**&nbsp;<a href="N_WolfCurses">WolfCurses</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static class New<T>

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "T:WolfCurses.TypeExtensions.New`1"\]</dd></dl>&nbsp;
The TypeExtensions.New(T) type exposes the following members.


## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_WolfCurses_TypeExtensions_New_1_Instance">Instance</a></td><td>
The instance.</td></tr></table>&nbsp;
<a href="#typeextensions.new(*t*)-class">Back to Top</a>

## Remarks
http://stackoverflow.com/a/16162475

## Examples
MyType me = New`MyType`.Instance

## Version Information


#### Wolf Curses
Supported in: 0.1<br />

## See Also


#### Reference
<a href="N_WolfCurses">WolfCurses Namespace</a><br />