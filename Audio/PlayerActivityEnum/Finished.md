# Finished field (Whetstone.Alexa.Audio.PlayerActivityEnum)
When a stream is finished playing, AudioPlayer must transition to the finished state. This is true for every stream in your playback queue. Even if there are streams queued to play, your client is required to send a PlaybackFinished event to AVS, 
            and subsequently, transition from the playing state to finished when each stream is finished playing.

## Signature
```csharp
public const PlayerActivityEnum Finished = 5;
```
