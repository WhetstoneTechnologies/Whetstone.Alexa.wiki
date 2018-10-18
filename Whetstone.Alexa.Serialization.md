## `CanFulfillSlotResponseConverter`

```csharp
public class Whetstone.Alexa.Serialization.CanFulfillSlotResponseConverter
    : JsonConverter

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | CanRead |  | 
| `Boolean` | CanWrite |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | CanConvert(`Type` objectType) |  | 
| `Object` | ReadJson(`JsonReader` reader, `Type` objectType, `Object` existingValue, `JsonSerializer` serializer) |  | 
| `void` | WriteJson(`JsonWriter` writer, `Object` value, `JsonSerializer` serializer) |  | 


## `JsonEnumConverter<T>`

```csharp
public class Whetstone.Alexa.Serialization.JsonEnumConverter<T>
    : JsonConverter

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | CanConvert(`Type` objectType) |  | 
| `Object` | ReadJson(`JsonReader` reader, `Type` objectType, `Object` existingValue, `JsonSerializer` serializer) |  | 
| `void` | WriteJson(`JsonWriter` writer, `Object` value, `JsonSerializer` serializer) |  | 


## `SerializationExtensions`

```csharp
public static class Whetstone.Alexa.Serialization.SerializationExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | GetDescriptionFromEnumValue(this `Enum` value) |  | 


## `SlotConverter`

```csharp
public class Whetstone.Alexa.Serialization.SlotConverter
    : JsonConverter

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | CanConvert(`Type` objectType) |  | 
| `Object` | ReadJson(`JsonReader` reader, `Type` objectType, `Object` existingValue, `JsonSerializer` serializer) |  | 
| `void` | WriteJson(`JsonWriter` writer, `Object` value, `JsonSerializer` serializer) |  | 


