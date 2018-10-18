## `CanFulfillEnum`

Used by the <see cref="T:Whetstone.Alexa.CanFulfill.CanFulfillResponseAttributes">CanFullfillResponseAttributes</see> to tell  Alexa whether the intent is supported by the Alexa skill.
```csharp
public enum Whetstone.Alexa.CanFulfill.CanFulfillEnum
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Yes | Use if your skill understands all slots, can fulfill all slots, and can fulfill the request in its entirety. | 
| `1` | No | Use if your skill cannot understand the intent, and/or cannot understand any of the slots, and/or cannot fulfill any of the slots. | 
| `2` | Maybe | Use if your skill can understand the intent, can partially or fully understand the slots, and can partially or fully fulfill the slots. | 


## `CanFulfillResponseAttributes`

```csharp
public class Whetstone.Alexa.CanFulfill.CanFulfillResponseAttributes

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `CanFulfillEnum` | CanFulfill | Must be set to string "YES" or "NO" | 
| `List<CanFulfillSlotResponse>` | Slots |  | 


## `CanFulfillSlotResponse`

```csharp
public class Whetstone.Alexa.CanFulfill.CanFulfillSlotResponse

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `CanFulfillEnum` | CanFulfill | Serializes to "YES", "NO" or "MAYBE" | 
| `CanFulfillEnum` | CanUnderstand | Serializes to "YES", "NO" or "MAYBE" | 
| `String` | Name |  | 


