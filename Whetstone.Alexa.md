## `AlexaErrorAttributes`

```csharp
public class Whetstone.Alexa.AlexaErrorAttributes

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Message |  | 
| `String` | Type |  | 


## `AlexaImageAttributes`

```csharp
public class Whetstone.Alexa.AlexaImageAttributes

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | LargeImageUrl |  | 
| `String` | SmallImageUrl |  | 


## `AlexaRequest`

```csharp
public class Whetstone.Alexa.AlexaRequest

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ContextAttributes` | Context |  | 
| `RequestAttributes` | Request |  | 
| `AlexaSession` | Session |  | 
| `String` | Version |  | 


## `AlexaResponse`

```csharp
public class Whetstone.Alexa.AlexaResponse

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `AlexaResponseAttributes` | Response |  | 
| `AlexaSessionAttributes` | Session |  | 
| `String` | Version |  | 


## `AlexaResponseAttributes`

```csharp
public class Whetstone.Alexa.AlexaResponseAttributes

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `CanFulfillResponseAttributes` | CanFulfill |  | 
| `CardAttributes` | Card |  | 
| `OutputSpeechAttributes` | OutputSpeech |  | 
| `RepromptAttributes` | Reprompt |  | 
| `Boolean` | ShouldEndSession |  | 


## `AlexaSession`

```csharp
public class Whetstone.Alexa.AlexaSession

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ApplicationAttributes` | Application |  | 
| `AlexaSessionAttributes` | Attributes |  | 
| `Boolean` | New |  | 
| `String` | SessionId |  | 
| `UserAttributes` | User | Alexa user data, including the UserId. | 


## `AlexaSessionAttributes`

```csharp
public class Whetstone.Alexa.AlexaSessionAttributes

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | MemberId |  | 
| `String` | NodeId |  | 


## `ApplicationAttributes`

```csharp
public class Whetstone.Alexa.ApplicationAttributes

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ApplicationId |  | 


## `BuiltInIntents`

Encloses the built-in intents supported by Alexa.
```csharp
public class Whetstone.Alexa.BuiltInIntents

```

Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | CancelIntent | Either of the following:  <list type="bullet"><item><description>Let the user cancel a transaction or task (but remain in the skill)</description></item><item><description>Let the user completely exit the skill</description></item></list> | 
| `String` | FallbackIntent | <para>Provides a fallback for user utterances that do not match any of your skill's intents.  Your AMAZON.FallbackIntent handler can give the user more details on what your skill does and how they can interact with it.</para>  <para>  (Available for English locales only)  </para> | 
| `String` | HelpIntent | Provide help about how to use the skill. See What Alexa Says (https://developer.amazon.com/designing-for-voice/what-alexa-says/)  for guidelines about contextualized help. | 
| `String` | LoopOffIntent | Lets the user request that the skill turn off a loop or repeat mode, usually for audio skills that stream a playlist of tracks. | 
| `String` | LoopOnIntent | Lets the user request that the skill turn on a loop or repeat mode, usually for audio skills that stream a playlist of tracks. | 
| `String` | MoreIntent | For use with display devices. Similar to the <see cref="F:Whetstone.Alexa.BuiltInIntents.ScrollDownIntent">AMAZON.ScrollDownIntent</see> and  <see cref="F:Whetstone.Alexa.BuiltInIntents.ScrollRightIntent">AMAZON.ScrollRightIntent</see>. | 
| `String` | NavigateHomeIntent | Navigate user to the device home screen. The skill session will end. | 
| `String` | NavigateSettingsIntent | Navigate user to the Device Settings screen, and the skill session will continue. | 
| `String` | NextIntent | Let the user navigate to the next item in a list. | 
| `String` | NoIntent | Let the user provide a negative response to a yes/no question for confirmation. | 
| `String` | PageDownIntent | For use with display devices. Similar to the <see cref="F:Whetstone.Alexa.BuiltInIntents.ScrollDownIntent">AMAZON.ScrollDownIntent</see>. | 
| `String` | PageUpIntent | For use with display devices. Similar to the <see cref="F:Whetstone.Alexa.BuiltInIntents.ScrollUpIntent">AMAZON.ScrollUpIntent</see>. | 
| `String` | PauseIntent | Let the user pause an action in progress, such as pausing a game or pausing an audio track that is playing. | 
| `String` | RepeatIntent | Let the user request to repeat the last action. | 
| `String` | ResumeIntent | Let the user resume or continue an action. | 
| `String` | ScrollDownIntent | For use with devices with screens. Scrolls the display down. | 
| `String` | ScrollLeftIntent | For use with devices with screens. Scrolls the display left. | 
| `String` | ScrollRightIntent | For use with devices with screens. Scrolls the display right. | 
| `String` | ScrollUpIntent | For use with devices with screens. Scrolls the display up. | 
| `String` | ShuffleOffIntent | Lets the user request that the skill turn <i>off</i> a shuffle mode, usually for audio skills that stream a playlist of tracks. | 
| `String` | ShuffleOnIntent | Lets the user request that the skill turn <i>on</i> a shuffle mode, usually for audio skills that stream a playlist of tracks. | 
| `String` | StartOverIntent | Let the user request to restart an action, such as restarting a game, transaction, or audio track. | 
| `String` | StopIntent | Either of the following:  <list type="bullet"><item><description>Let the user stop an action(but remain in the skill)</description></item><item><description>Let the user completely exit the skill</description></item></list> | 
| `String` | YesIntent | Let the user provide a positive response to a yes/no question for confirmation. | 


## `CardAttributes`

```csharp
public class Whetstone.Alexa.CardAttributes

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Content |  | 
| `AlexaImageAttributes` | ImageAttributes |  | 
| `List<String>` | Permissions |  | 
| `String` | Text |  | 
| `String` | Title |  | 
| `CardType` | Type |  | 


## `CardBuilder`

```csharp
public static class Whetstone.Alexa.CardBuilder

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `CardAttributes` | GetPermissionRequestCard(`PersonalDataType` dataType) |  | 
| `CardAttributes` | GetPermissionRequestCard(`PersonalDataType` dataType, `String` text) |  | 
| `CardAttributes` | GetPermissionRequestCard(`IEnumerable<PersonalDataType>` dataTypes, `String` text) |  | 
| `CardAttributes` | GetSimpleCardResponse(`String` title, `String` textResponse) |  | 
| `CardAttributes` | GetStandardCardResponse(`String` title, `String` textResponse, `String` smallImageUrl, `String` largeImageUrl) |  | 


## `CardType`

```csharp
public enum Whetstone.Alexa.CardType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Simple |  | 
| `1` | Standard |  | 
| `2` | LinkAccount |  | 
| `3` | AskForPermissionsConsent |  | 


## `ContextAttributes`

```csharp
public class Whetstone.Alexa.ContextAttributes

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `AudioRequestAttributes` | Audio |  | 
| `Object` | Display |  | 
| `SystemAttributes` | System |  | 
| `ViewportAttributes` | Viewport |  | 


## `DeviceAttributes`

```csharp
public class Whetstone.Alexa.DeviceAttributes

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DeviceId |  | 


## `IntentAttributes`

```csharp
public class Whetstone.Alexa.IntentAttributes

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Name |  | 
| `List<SlotAttributes>` | Slots |  | 


## `IntentModel`

```csharp
public class Whetstone.Alexa.IntentModel

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Name |  | 
| `List<String>` | Samples |  | 
| `List<SlotModel>` | Slots |  | 


## `InteractionModel`

```csharp
public class Whetstone.Alexa.InteractionModel

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `LanguageModel` | LanguageModel |  | 


## `LanguageModel`

```csharp
public class Whetstone.Alexa.LanguageModel

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `List<IntentModel>` | Intents |  | 
| `String` | InvocationName |  | 
| `List<SlotTypeModel>` | SlotTypes |  | 


## `OutputSpeechAttributes`

```csharp
public class Whetstone.Alexa.OutputSpeechAttributes

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Ssml |  | 
| `String` | Text |  | 
| `OutputSpeechType` | Type |  | 


## `OutputSpeechType`

```csharp
public enum Whetstone.Alexa.OutputSpeechType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | PlainText |  | 
| `1` | Ssml |  | 


## `PermissionAttributes`

Alexa permission attributes coming in on an Alexa request.
```csharp
public class Whetstone.Alexa.PermissionAttributes

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ConsentToken | This is used with the Alexa List management API. | 


## `RepromptAttributes`

```csharp
public class Whetstone.Alexa.RepromptAttributes

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `OutputSpeechAttributes` | OutputSpeech |  | 


## `RequestAttributes`

```csharp
public class Whetstone.Alexa.RequestAttributes

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `AlexaErrorAttributes` | Error |  | 
| `IntentAttributes` | Intent |  | 
| `String` | Locale |  | 
| `String` | Reason |  | 
| `String` | RequestId |  | 
| `Nullable<Boolean>` | ShouldLinkResultBeReturned |  | 
| `DateTime` | Timestamp |  | 
| `String` | TimestampEpoch |  | 
| `RequestType` | Type |  | 


## `RequestType`

```csharp
public enum Whetstone.Alexa.RequestType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | LaunchRequest |  | 
| `1` | IntentRequest |  | 
| `2` | SessionEndedRequest |  | 
| `3` | CanFulfillIntentRequest |  | 


## `SlotAttributes`

```csharp
public class Whetstone.Alexa.SlotAttributes

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Id |  | 
| `String` | Name |  | 
| `String` | Value |  | 


## `SlotEntry`

```csharp
public class Whetstone.Alexa.SlotEntry

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Id |  | 
| `SlotValueItem` | SlotValue |  | 


## `SlotModel`

```csharp
public class Whetstone.Alexa.SlotModel

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Name |  | 
| `String` | Type |  | 


## `SlotTypeModel`

```csharp
public class Whetstone.Alexa.SlotTypeModel

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Name |  | 
| `List<SlotEntry>` | Values |  | 


## `SlotValueItem`

```csharp
public class Whetstone.Alexa.SlotValueItem

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `List<String>` | Synonyms |  | 
| `String` | Value |  | 


## `SystemAttributes`

```csharp
public class Whetstone.Alexa.SystemAttributes

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ApiAccessToken |  | 
| `String` | ApiEndpoint |  | 
| `ApplicationAttributes` | Application |  | 
| `DeviceAttributes` | Device |  | 
| `UserAttributes` | User |  | 


## `UserAttributes`

Represents the Alexa user. Encapsulates the UserId and the ConsentToken.
```csharp
public class Whetstone.Alexa.UserAttributes

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `PermissionAttributes` | Permissions | Permissions are populated if the user has granted the skill access to user information like email, address, etc. | 
| `String` | UserId | Unique and immutable Alexa skill user id. Returning users can be identified using this value. | 


## `ViewportAttributes`

```csharp
public class Whetstone.Alexa.ViewportAttributes

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | CurrentPixelHeight |  | 
| `Int32` | CurrentPixelWidth |  | 
| `Int32` | DotsPerInch |  | 
| `List<Object>` | Keyboard | The internal values of the keyboard object are unknown. | 
| `Int32` | PixelHeight |  | 
| `Int32` | PixelWidth |  | 
| `ViewportShape` | Shape |  | 
| `List<String>` | Touch |  | 


## `ViewportExperienceAttributes`

```csharp
public class Whetstone.Alexa.ViewportExperienceAttributes

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | ArcMinuteHeight |  | 
| `Int32` | ArcMinutesWidth |  | 
| `Boolean` | CanResize |  | 
| `Boolean` | CanRotate |  | 


## `ViewportShape`

```csharp
public enum Whetstone.Alexa.ViewportShape
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Rectangle |  | 
| `1` | Round |  | 


