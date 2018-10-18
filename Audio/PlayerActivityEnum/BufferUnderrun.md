# BufferUnderrun field (Whetstone.Alexa.Audio.PlayerActivityEnum)
AudioPlayer must transition to the buffer_underrun state when the client is being fed data slower than it is being read. 
            AudioPlayer must remain in this state until the buffer is full enough to resume playback, 
            at which point it must return to the playing state.

## Signature
```csharp
public const PlayerActivityEnum BufferUnderrun = 4;
```
