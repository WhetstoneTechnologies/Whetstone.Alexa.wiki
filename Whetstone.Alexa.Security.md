## `AlexaSecurityErrorResponse`

```csharp
public class Whetstone.Alexa.Security.AlexaSecurityErrorResponse

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Code |  | 
| `String` | Message |  | 
| `String` | Type |  | 


## `AlexaSecurityException`

```csharp
public class Whetstone.Alexa.Security.AlexaSecurityException
    : Exception, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ErrorCode |  | 
| `String` | ErrorType |  | 
| `Nullable<HttpStatusCode>` | StatusCode | Status code of the Alexa http response. | 


## `AlexaSecurityInfo`

```csharp
public class Whetstone.Alexa.Security.AlexaSecurityInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | AccessToken |  | 
| `String` | ApiEndpoint |  | 
| `String` | DeviceId |  | 


## `AlexaUserDataManager`

```csharp
public class Whetstone.Alexa.Security.AlexaUserDataManager

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<String>` | GetAlexaUserEmailAsync(`String` apiEndpoint, `String` apiToken) |  | 
| `Task<AlexaUserFullAddress>` | GetAlexaUserFullAddressAsync(`String` apiEndpoint, `String` apiToken, `String` deviceId) |  | 
| `Task<String>` | GetAlexaUserFullNameAsync(`String` apiEndpoint, `String` apiToken) | Retrieves the user's full name if it is available. | 
| `Task<String>` | GetAlexaUserGivenNameAsync(`String` apiEndpoint, `String` apiToken) | Retrieves the user's full name if it is available. | 
| `Task<AlexaUserPhoneNumber>` | GetAlexaUserPhoneNumberAsync(`String` apiEndpoint, `String` apiToken) |  | 
| `Task<AlexaUserPostalCode>` | GetAlexaUserPostalCodeAsync(`String` apiEndpoint, `String` apiToken, `String` deviceId) |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | GetPermissionToken(`PersonalDataType` personalDataType) |  | 


## `AlexaUserFullAddress`

```csharp
public class Whetstone.Alexa.Security.AlexaUserFullAddress

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | AddressLine1 |  | 
| `String` | AddressLine2 |  | 
| `String` | AddressLine3 |  | 
| `String` | City |  | 
| `String` | CountryCode |  | 
| `String` | DistrictOrCounty |  | 
| `String` | PostalCode |  | 
| `String` | StateOrRegion |  | 


## `AlexaUserPhoneNumber`

```csharp
public class Whetstone.Alexa.Security.AlexaUserPhoneNumber

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | CountryCode |  | 
| `String` | PhoneNumber |  | 


## `AlexaUserPostalCode`

```csharp
public class Whetstone.Alexa.Security.AlexaUserPostalCode

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | CountryCode |  | 
| `String` | PostalCode |  | 


## `PersonalDataType`

```csharp
public enum Whetstone.Alexa.Security.PersonalDataType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `1` | FullAddress |  | 
| `2` | PostalCode |  | 
| `3` | PhoneNumber |  | 
| `4` | Email |  | 
| `5` | FullName |  | 
| `6` | GivenName |  | 


