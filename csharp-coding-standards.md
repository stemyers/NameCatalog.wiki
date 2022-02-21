# C# Coding Standards

## StyleCop.Analyzers

Provides warnings that indicate style and consistency rule violations in C# code. The warnings are organized into rule areas such as documentation, layout, naming, ordering, readability, spacing, and so forth. Each warning signifies a violation of a style or consistency rule. This section provides an explanation of each of the default StyleCop.Analyzers rules.

The default rules are 95% inline with our conventions, where this differs is documented below.

#### Rule areas
**[Spacing Rules (SA1000-)](https://github.com/DotNetAnalyzers/StyleCopAnalyzers/blob/master/documentation/SpacingRules.md)**

Rules which enforce spacing requirements around keywords and symbols in the code.

**[Readability Rules (SA1100-)](https://github.com/DotNetAnalyzers/StyleCopAnalyzers/blob/master/documentation/ReadabilityRules.md)**

Rules which ensure that the code is well-formatted and readable.

>>>
Overridden defaults:

`PrefixLocalCallsWithThis` disabled, better to not prefix class member calls with 'this.' unless there is actual ambiguity with an inherited class or static member.

`PrefixCallsCorrectly` disabled, better to not prefix class member calls with 'this.', 'base.', 'object.' unless there is necessary.
>>>

**[Ordering Rules (SA1200-)](https://github.com/DotNetAnalyzers/StyleCopAnalyzers/blob/master/documentation/OrderingRules.md)**

Rules which enforce a standard ordering scheme for code contents.

**[Naming Rules (SA1300-)](https://github.com/DotNetAnalyzers/StyleCopAnalyzers/blob/master/documentation/NamingRules.md)**

Rules which enforce naming requirements for members, types, and variables.
>>>
Overridden defaults:

`StaticReadonlyFieldsMustBeginWithUpperCaseLetter` disabled

`FieldNamesMustNotBeginWithUnderscore` disabled
>>>

**[Maintainability Rules (SA1400-)](documentation/MaintainabilityRules.md)**

Rules which improve code maintainability.

**[Layout Rules (SA1500-)](https://github.com/DotNetAnalyzers/StyleCopAnalyzers/blob/master/documentation/MaintainabilityRules.md)**

Rules which enforce code layout and line spacing.

**[Documentation Rules (SA1600-)](https://github.com/DotNetAnalyzers/StyleCopAnalyzers/blob/master/documentation/DocumentationRules.md)**

Rules which verify the content and formatting of code documentation.

>>>
Overridden defaults:

`ElementsMustBeDocumented` disabled, considered optional, prefer well named variables, methods etc. to comments

`PartialElementsMustBeDocumented` disabled, considered optional, prefer well named classes and codebase organisation to comments

`EnumerationItemsMustBeDocumented` disabled, considered optional prefer well named members to comments

`ElementParametersMustBeDocumented` disabled, considered optional prefer well named parameter names to comments

 `ElementReturnValueMustBeDocumented` disabled, considered optional prefer well named methods to comments

 `GenericTypeParametersMustBeDocumented`disabled, considered optional prefer well named parameters to comments

 `FileMustHaveHeader` disabled, considered optional
>>>

**[Alternative Rules (SX0000-)](https://github.com/DotNetAnalyzers/StyleCopAnalyzers/blob/master/documentation/AlternativeRules.md)**

Rules which offer a non-standard extension to the default StyleCop behavior.

**[Special Rules (SA0000-)](https://github.com/DotNetAnalyzers/StyleCopAnalyzers/blob/master/documentation/SpecialRules.md)**

Rules which provide special functionality like workarounds, configuration errors, etc.

#### Additional documentation
**[Configuration](documentation/Configuration.md)**

Describes the configuration options for StyleCop.Analyzers

**[How to enable the configuration](documentation/EnableConfiguration.md)**

Describes how to enable the **stylecop.json** file for usage.

**[Known changes](documentation/KnownChanges.md)**

Describes the known differences between StyleCop Analyzers and StyleCop Classic.

## ReSharper Code Styles

Default rules are used with the exception of the below:
>>>
Overridden defaults:

`ThisQualifier` disabled, inline with StyleCop rule configuration

`PrivateInstanceFields` prefixed defined as '_' inline with naming conventions and StyleCop rule configuration

>>>

## Sonar Lint 
SonarQube is used for continous code inspection to ensure code quality is met across our codebases.
SonarLint is the rules engine within SonarQube that helps flag programming errors, bugs, stylistic errors and security warnings to detect quality issues. 

Find out more about the rules in place here [https://rules.sonarsource.com/csharp](https://rules.sonarsource.com/csharp)

## General Code Conventions

#### Do use string interpolation

```csharp
string age = $"{p.Name} is {p.Age} year{{s}} old";
```
The above is preferred to using `string.Format`
```csharp
string age = string.Format("{0} is {1} year{{s}} old", p.Name, p.Age);
```

#### Can use expression bodies for read only property accessors

```csharp
public string Name => First + " " + Last;
```
The above is preferred to using property getter for read only properties
```csharp
public string Name 
{ 
    get { return First + " " + Last; }
}
```
#### Can use null-conditional operators

```csharp
int? length = customers?.Length; // null if customers is null
Customer first = customers?[0];  // null if customers is null
```

The null-conditional operator is conveniently used together with the null coalescing operator ??:
```csharp
int length = customers?.Length ?? 0; // 0 if customers is null
```

## Formatting ##

#### Do use line separation to format LINQ queries for readability

```csharp
var itemInfo = Items
    .Where(r => r.ItemInfo is GeneralInfo)
    .Select(r => r.ItemInfo)
    .Cast<GeneralInfo>()
    .FirstOrDefault(r => r.Ref == ref);
```

#### Do put all parameters on a separate line when the length of a method signature extends beyond a readable width ####

```csharp
public MyConstuctor(
    IApplicationService applicationService,
    MyObjectBuilder builder,
    ICommandDispatcher commandDispatcher,
    IEntityRepository entityRepository)
{
}
```
