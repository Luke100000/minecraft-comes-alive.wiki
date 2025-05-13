# TTS

Since version 7.5.13, an online TTS is available directly in the mod; no further resource-packs are required.
However, it requires an internet connection.

* `/mca tts default` to turn it on, when in Singleplayer.

Or via the config:
```json
"enableOnlineTTS": true,
"onlineTTSModel": "default",
```

Following models are available:

* `default`: Supports 17 languages with decent quality, but does **not** speak ChatAI's output aloud.
* `realtime`: Faster with lower quality, but compatible with ChatAI.
* `elevenlabs`: Uses ElevenLabs' high-quality TTS. Requires setting `elevenlabsPrivateAPIkey` in the config.
* `player2`: Uses [Player2](https://player2.game/)'s TTS model. (Requires their client to be running!)
