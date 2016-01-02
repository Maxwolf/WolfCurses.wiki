# AttributeExtensions.GetTypesWith(*TAttribute*) Method 
 

Find all the classes which have a custom attribute I've defined on them, and I want to be able to find them on-the-fly when an application is using my library.

**Namespace:**&nbsp;<a href="N_WolfCurses">WolfCurses</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<Type> GetTypesWith<TAttribute>(
	bool inherit
)
where TAttribute : Attribute

```


#### Parameters
&nbsp;<dl><dt>inherit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />The inherit.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TAttribute</dt><dd>\[Missing <typeparam name="TAttribute"/> documentation for "M:WolfCurses.AttributeExtensions.GetTypesWith``1(System.Boolean)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>)<br />The [!:IEnumerable].

## Remarks
http://stackoverflow.com/a/720171

## Version Information


#### Wolf Curses
Supported in: 0.1<br />

## See Also


#### Reference
<a href="T_WolfCurses_AttributeExtensions">AttributeExtensions Class</a><br /><a href="N_WolfCurses">WolfCurses Namespace</a><br />