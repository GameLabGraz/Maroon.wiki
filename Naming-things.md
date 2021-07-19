> :warning: **Deprecated**: Conventions are currently not consistent, information on this page is incorrect

## Folders and Files

* Top level directories are kebab-case
* Directory names and file names are PascalCase, e.g. MyFile.cs
* Where possible the file name should be the same as the name of the main class in the file, e.g. MyClass.cs
* In general, prefer one core class per file

## Word Choice
✔️ DO choose easily readable identifier names.\
For example, a property named HorizontalAlignment is more English-readable than AlignmentHorizontal.

✔️ DO favor readability over brevity.\
The property name CanScrollHorizontally is better than ScrollableX (an obscure reference to the X-axis).

## Capitalization Conventions
To differentiate words in an identifier, capitalize the first letter of each word in the identifier. Do not use underscores to differentiate words.

Capitalize the first character of each word (including acronyms over two letters in length), as shown in the following examples: `PropertyDescriptor`, `HtmlTag`

## Code

    Names of classes, methods, enumerations, public fields, public properties, namespaces: PascalCase.
    Names of local variables, parameters: camelCase.
    Names of private, protected, internal and protected internal fields and properties: _camelCase.
    Naming convention is unaffected by modifiers such as const, static, readonly, etc.
    For casing, a “word” is anything written without internal spaces, including acronyms. For example, MyRpc instead of MyRPC.
    Names of interfaces start with I, e.g. IInterface.

## Inspiration

These conventions are mainly based on the [Microsoft .NET Framework Design Guidelines](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/).\
These are noteworthy pages of these guidelines:
* [Naming Guidelines: Overview](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/naming-guidelines)
* [Naming Guidelines: Capitalization Conventions](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/capitalization-conventions)
* [Naming Guidelines: General Naming Conventions](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/general-naming-conventions)

The conventions for C# are also based on the Microsoft C# conventions:
* [Microsoft C# Coding Conventions](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions)
* [.NET C# Coding Style on GitHub](https://github.com/dotnet/runtime/blob/master/docs/coding-guidelines/coding-style.md)

Other popular conventions and guidelines (which are similar, but have some conflicting rules) are:
* [C# at Google Style Guide](https://google.github.io/styleguide/csharp-style.html)

## Note
Microsoft themselves seem to have conflicting rules too:
* Microsoft Capitalization Conventions:\
Do not use underscores to differentiate words, or for that matter, anywhere in identifiers.
* Microsoft C# Coding Conventions:\
Use camel casing ("camelCasing") when naming `private` or `internal` fields, and prefix them with `_`.
* 🤔
***