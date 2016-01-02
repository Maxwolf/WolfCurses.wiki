# AttributeExtensions.GetEnumAttribute(*T*) Method 
 

Extension method for enum's that helps with getting custom attributes off of enum values

**Namespace:**&nbsp;<a href="124828a7-3644-9d4a-773d-aaddfd8bdd20">WolfCurses</a><br />**Assembly:**&nbsp;WolfCurses (in WolfCurses.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static T GetEnumAttribute<T>(
	this Enum enumValue
)
where T : Attribute

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetEnumAttribute(Of T As Attribute) ( 
	enumValue As Enum
) As T
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
generic<typename T>
where T : Attribute
static T GetEnumAttribute(
	Enum^ enumValue
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetEnumAttribute : 
        enumValue : Enum -> 'T  when 'T : Attribute

```


#### Parameters
&nbsp;<dl><dt>enumValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1zt1ybx4" target="_blank">System.Enum</a><br />The enum Value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:WolfCurses.AttributeExtensions.GetEnumAttribute``1(System.Enum)"\]</dd></dl>

#### Return Value
Type: *T*<br />The [!:T].

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/1zt1ybx4" target="_blank">Enum</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="38b3bbf4-cd29-5c72-235c-6c63a94fba9a">AttributeExtensions Class</a><br /><a href="124828a7-3644-9d4a-773d-aaddfd8bdd20">WolfCurses Namespace</a><br />