# Randomizer.Next Method (Int32, Int32)
 

Returns a random number within a specified range.

**Namespace:**&nbsp;<a href="N_WolfCurses">WolfCurses</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public int Next(
	int minValue,
	int maxValue
)
```


#### Parameters
&nbsp;<dl><dt>minValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The inclusive lower bound of the random number returned.</dd><dt>maxValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The exclusive upper bound of the random number returned. *maxValue* must be greater than or equal to *minValue*.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />A 32-bit signed integer greater than or equal to *minValue* and less than *maxValue*; that is, the range of return values includes *minValue* but not *maxValue*. If *minValue* equals *maxValue*, *minValue* is returned.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*minValue* is greater than *maxValue*.</td></tr></table>

## Version Information


#### Wolf Curses
Supported in: 0.1<br />

## See Also


#### Reference
<a href="T_WolfCurses_Randomizer">Randomizer Class</a><br /><a href="Overload_WolfCurses_Randomizer_Next">Next Overload</a><br /><a href="N_WolfCurses">WolfCurses Namespace</a><br />