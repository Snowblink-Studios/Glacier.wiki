<br/>

# Naming
## Script Filename
Pascal case (i.e. `WaterBottle.cs`)  
Pascal case (i.e. `IBottle.cs`)
## Unity ScriptableObjects
- For scripts, Pascal case with `"SO"` suffix (i.e. `EventChannelSO.cs`)  
- For assets, use underscores then suffix `"EventChannel"` for EventChannels  
i.e. `OnClick_EventChannelSO.asset`  
- Use underscores then parameters then suffix `"EventChannel"` for EventChannels  
i.e. `OnNameChanged_String_EventChannelSO.asset`  
i.e. `OnLevelLoaded_Int_Inventory_EventChannelSO.asset`
## Unity Serialized Fields
Camel case WITHOUT underscore prefix
```csharp
private bool isCritical;
```
## Private / Protected Variables
Camel case WITH underscore prefix
```csharp
private bool _isCritical;
```
## Public Variables
Camel case WITHOUT underscore prefix
```csharp
public bool isCritical;
```
## Local Variables
Camel case WITHOUT underscore prefix
```csharp
var isValidAnswer = false;
```
## Method Parameters
Camel case WITHOUT underscore prefix
```csharp
private void SetDamage(int fullDamage);
```
## Properties
Pascal case
```csharp
public int BaseDamage { get { return baseDamage; } }
```
## Unity Events
Camel case
```csharp
private UnityEvent<int> onTakeDamage;
```

---
<br/>

# Spacing
## Serialized Fields
DO NOT declare the variable on the same line.
```csharp
[SerializeField]
private int baseDamage;
```
## Vertical Spaces
AVOID more than one consecutive vertical spaces.
```csharp
private int _age;
// ← this is 1 vertical space
// ← AVOID more than 1 vertical spaces
public void SetAge(int age) {
}
```
## Horizontal Spaces
Add 1 space after IF, ELSE, SWITCH, FOR, WHILE before the open parenthesis but NOT
after method names.
```csharp
while (isValid)
```
```csharp
CallMethod();
```
Add 1 space before curly brackets
```csharp
while (isValid) {
```
```csharp
CallMethod() {
```
Add 1 space after commas
```csharp
CallMethod(argument1, argument2, argument3)
```
AVOID unnecessary white spaces
```csharp
var unitList = new List<Unit>(); // ← AVOID blank spaces after the semicolon
```
---
<br/>

# Scoping
## Curly Brackets Position
Open curly brackets SHOULD be on the same line.
```csharp
foreach (var item in items) { // ← this should be on the same line
}
```
## If / Else / Loops / Switches
ALWAYS use curly brackets
```csharp
if (age == 10) {
}
```
---
<br/>

# Class Elements Hierarchy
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