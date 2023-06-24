<br/>

# Naming
## Script Filename
- Pascal case (i.e. `WaterBottle.cs`)
- Pascal case (i.e. `IBottle.cs`)
## Unity ScriptableObjects
- Pascal case with SO suffix (i.e. `EventChannelSO.cs`)
## Unity Serialized Fields
- Camel case WITHOUT underscore prefix
```csharp
private bool isCritical;
```
## Private / Protected Variables
- Camel case WITH underscore prefix
```csharp
private bool _isCritical;
```
## Public Variables (AVOID these)
- Camel case WITHOUT underscore prefix
```csharp
public bool isCritical;
```
## Local Variables
- Camel case WITHOUT underscore prefix
```csharp
var isValidAnswer = false;
```
## Method Parameters
- Camel case WITHOUT underscore prefix
```csharp
private void SetDamage(int fullDamage);
```
## Properties
- Pascal case
```csharp
public int BaseDamage { get { return baseDamage; } }
```
## Unity Events
- Camel case
```csharp
private UnityEvent<int> onTakeDamage;
```

---
<br/>

# Spacing
## Serialized Fields
- DO NOT declare the variable on the same line.
```csharp
[SerializeField]
private int baseDamage;
```
Vertical Spaces
- AVOID more than one consecutive vertical spaces.
For example:
private int _age;
// ← this is 1 vertical space
// ← AVOID more than 1 vertical spaces
public void SetAge(int age) { }
Horizontal Spaces
- Add 1 space after IF, ELSE, SWITCH, FOR, WHILE before the open parenthesis but NOT
after method names.
For example:
- while (isValid)
- CallMethod()
- Add 1 space before curly brackets
For example:
- while (isValid) {
- CallMethod() {
- Add 1 space after commas
For example:
- CallMethod(argument1, argument2, argument3)
- AVOID unnecessary white spaces
For example:
var unitList = new List<Unit>(); // ← AVOID blank spaces after the
semicolon
Scoping
Curly Brackets Position
- Open curly brackets SHOULD be on the same line.
For example:
foreach (var item in items) { // ← this should be on the same line
}
If / Else / Loops / Switches
- ALWAYS use curly brackets
For example:
if (age == 10) {
}
Class Elements Hierarchy
1. Namespace if necessary
2. Class/Enum/Interface name
3. Statics
4. Serialized Fields
5. Events
6. Public Properties
7. Protected Properties
8. Public Variables
9. Protected Variables
10. Private Variables
11. Public Methods
12. Protected Methods
13. Private Methods