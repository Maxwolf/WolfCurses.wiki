# Window(*TCommands*, *TData*).UserData Property 
 

Intended to be overridden in abstract class by generics to provide method to return object that contains all the data for parent game Windows.

**Namespace:**&nbsp;<a href="124828a7-3644-9d4a-773d-aaddfd8bdd20">WolfCurses</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
protected TData UserData { get; }
```

**VB**<br />
``` VB
Protected ReadOnly Property UserData As TData
	Get
```

**C++**<br />
``` C++
protected:
property TData UserData {
	TData get ();
}
```

**F#**<br />
``` F#
member UserData : 'TData with get

```


#### Property Value
Type: <a href="fc7bb610-b01c-7037-cfc4-4ed06652b27c">*TData*</a>

## See Also


#### Reference
<a href="fc7bb610-b01c-7037-cfc4-4ed06652b27c">Window(TCommands, TData) Class</a><br /><a href="124828a7-3644-9d4a-773d-aaddfd8bdd20">WolfCurses Namespace</a><br />