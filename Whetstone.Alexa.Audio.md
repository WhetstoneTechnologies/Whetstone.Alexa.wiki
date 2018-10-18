## `AudioRequestAttributes`

Contains the state of audio player on the user's device.
```csharp
public class Whetstone.Alexa.Audio.AudioRequestAttributes

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `PlayerActivityEnum` | PlayerActivity | Indicates the client status of the audio player. Defaults to Stopped on launch. | 


## `PlayerActivityEnum`

Indicates state of the audio player interface
```csharp
public enum Whetstone.Alexa.Audio.PlayerActivityEnum
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Idle | AudioPlayer is only in an idle state when a product is initially powered on or rebooted and prior to acting on a Play directive. | 
| `1` | Playing | When your client initiates playback of an audio stream, AudioPlayer must transition from an idle state to playing. | 
| `2` | Stopped | Default value of the request when starting a new session. | 
| `3` | Paused | AudioPlayer must transition to the paused state when audio on the Content channel is paused to accommodate a higher priority input/output (such as user or Alexa speech). | 
| `4` | BufferUnderrun | AudioPlayer must transition to the buffer_underrun state when the client is being fed data slower than it is being read.  AudioPlayer must remain in this state until the buffer is full enough to resume playback,  at which point it must return to the playing state. | 
| `5` | Finished | When a stream is finished playing, AudioPlayer must transition to the finished state. This is true for every stream in your playback queue. Even if there are streams queued to play, your client is required to send a PlaybackFinished event to AVS,  and subsequently, transition from the playing state to finished when each stream is finished playing. | 


