# Window(*TCommands*, *TData*).Compare Method 
 

The compare.

**Namespace:**&nbsp;<a href="124828a7-3644-9d4a-773d-aaddfd8bdd20">WolfCurses</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public override int Compare(
	IWindow x,
	IWindow y
)
```

**VB**<br />
``` VB
Public Overrides Function Compare ( 
	x As IWindow,
	y As IWindow
) As Integer
```

**C++**<br />
``` C++
public:
virtual int Compare(
	IWindow^ x, 
	IWindow^ y
) override
```

**F#**<br />
``` F#
abstract Compare : 
        x : IWindow * 
        y : IWindow -> int 
override Compare : 
        x : IWindow * 
        y : IWindow -> int 
```


#### Parameters
&nbsp;<dl><dt>x</dt><dd>Type: <a href="c483de91-7b4f-478a-2a7f-582f5b68d117">WolfCurses.IWindow</a><br />The x.</dd><dt>y</dt><dd>Type: <a href="c483de91-7b4f-478a-2a7f-582f5b68d117">WolfCurses.IWindow</a><br />The y.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/xh5ks3b3" target="_blank">IComparer(T).Compare(T, T)</a><br /><a href="http://msdn2.microsoft.com/en-us/library/xh5ks3b3" target="_blank">IComparer(T).Compare(T, T)</a><br />

## See Also


#### Reference
<a href="fc7bb610-b01c-7037-cfc4-4ed06652b27c">Window(TCommands, TData) Class</a><br /><a href="124828a7-3644-9d4a-773d-aaddfd8bdd20">WolfCurses Namespace</a><br />