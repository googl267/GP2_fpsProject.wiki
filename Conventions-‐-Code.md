## C# Coding Conventions
For the most part any pushed or merged C# code should follow [Microsofts Coding Conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions) and be formatted with [Csharpier](https://csharpier.com/). However some slight modifications and additionally some highlights to the convention are listed below.

### Formatting
csharpier should be used to format all files before committing

config json:
```
{
    "printWidth": 120,
    "useTabs": false,
    "tabWidth": 8,
    "endOfLine": "ls"
}
```

### Types
It is important to understand that the `var` keyword does not mean "variant" and does not indicate that the variable is loosely typed, or late-bound. It just means that the compiler determines and assigns the most appropriate type.

The var keyword may be used in the following contexts:
- On local variables (variables declared at method scope)
- In a [for](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements#the-for-statement) initialization statement: `for (var x = 1; x < 10; x++)`
- In a [foreach](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements#the-foreach-statement) initialization statement: `foreach (var item in list) {...}`

### Naming conventions
#### Variables
- Camel Case (variableName)
- getter-setters should use Pascal Case (VaraibleName)
- booleans should start with "is", "can", or "should"
- keycodes should start with "key"
- vector3s should start with "center", "position", or "direction"

#### Functions
- Pascal Case (FunctionName)
- Functions that return a value should start with "Get"
- Functions that take an input should start with "Set"
- Functions that change global variables should start with "Apply"
- Functions that have conditions should start with "Handle"

#### Constants
- Upper Snake Case (CONSTAINT_NAME)

### Key points
#### String
Use string interpolation to concatenate short strings, as shown in the following code
```
string displayName = $"{nameList[n].LastName}, {nameList[n].FirstName}";
```
To append strings in loops, especially when you're working with large amounts of text, use a System.Text.StringBuilder object.
```
var phrase = "lalalalalalalalalalalalalalalalalalalalalalalalalalalalalala";
var manyPhrases = new StringBuilder();
for (var i = 0; i < 10000; i++)
{
    manyPhrases.Append(phrase);
}
//Console.WriteLine("tra" + manyPhrases);
```

#### Referencing Statics
As Microsofts specification states, always reference a static with its class name to avoid future confusion

### Documentation Comments
See [Microsofts XML specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/xmldoc/)

