# Awesome Speech AI

Models and tools for speech recognition, synthesis, speaker analysis and spoken conversation.

Maintained by [ATC Research](https://github.com/audio-technology-club).

## Find a starting point

| You want to | Start with |
| --- | --- |
| Transcribe files in Python | [faster-whisper](https://github.com/SYSTRAN/faster-whisper) |
| Run speech recognition on a device | [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) or [whisper.cpp](https://github.com/ggml-org/whisper.cpp) |
| Add speaker labels | [pyannote.audio](https://github.com/pyannote/pyannote-audio) |
| Build a live voice pipeline | [Pipecat](https://github.com/pipecat-ai/pipecat) or [LiveKit Agents](https://github.com/livekit/agents) |
| Train a speech model | [ESPnet](https://github.com/espnet/espnet) or [SpeechBrain](https://github.com/speechbrain/speechbrain) |

## Contents

- [Speech recognition](#speech-recognition)
- [Speech synthesis](#speech-synthesis)
- [Voice conversion](#voice-conversion)
- [Speaker analysis and diarization](#speaker-analysis-and-diarization)
- [Speech translation and alignment](#speech-translation-and-alignment)
- [Real-time speech and voice agents](#real-time-speech-and-voice-agents)
- [Training toolkits and recipes](#training-toolkits-and-recipes)
- [Evaluation](#evaluation)

## Speech recognition

- [Whisper](https://github.com/openai/whisper) - Multilingual transcription and speech translation, with downloadable models and reference inference code.
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) - CTranslate2 implementation of Whisper for Python transcription pipelines.
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) - Whisper inference in C and C++, with CPU and hardware-specific backends.
- [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) - On-device speech recognition and speech processing across desktop, mobile and embedded platforms.
- [FunASR](https://github.com/modelscope/FunASR) - Speech recognition toolkit with pretrained models, punctuation and timestamping components.
- [NeMo-Speech.cpp](https://github.com/NVIDIA/NeMo-Speech.cpp) - Native C++ inference runtime for NVIDIA speech models, built on ggml.

## Speech synthesis

- [Chatterbox](https://github.com/resemble-ai/chatterbox) - Text-to-speech models with voice conditioning and reference inference examples.
- [CosyVoice](https://github.com/QwenAudio/CosyVoice) - Multilingual speech synthesis with reference-audio voice conditioning and streaming inference support.
- [F5-TTS](https://github.com/SWivid/F5-TTS) - Flow-matching text-to-speech with inference, training and fine-tuning code.
- [Fish Speech](https://github.com/fishaudio/fish-speech) - Speech synthesis and voice cloning with training and inference tools.
- [Piper](https://github.com/OHF-Voice/piper1-gpl) - Local text-to-speech engine for applications that need speech without a cloud service.
- [SpeechT5](https://github.com/microsoft/SpeechT5) - Speech-text pretraining research with speech synthesis and voice conversion implementations. Upstream is archived.

## Voice conversion

- [OpenVoice](https://github.com/myshell-ai/OpenVoice) - Voice cloning and tone-color conversion with cross-lingual examples.
- [Seed-VC](https://github.com/Plachtaa/seed-vc) - Voice conversion research with inference examples and reference-audio conditioning. Upstream is archived.

## Speaker analysis and diarization

- [pyannote.audio](https://github.com/pyannote/pyannote-audio) - Speaker diarization pipelines and neural components for speech activity and speaker analysis.
- [WeSpeaker](https://github.com/wenet-e2e/wespeaker) - Speaker embedding, verification and diarization recipes.
- [Silero VAD](https://github.com/snakers4/silero-vad) - Voice activity detection with PyTorch and ONNX inference examples.

## Speech translation and alignment

- [Seamless Communication](https://github.com/facebookresearch/seamless_communication) - Multilingual speech translation research, model inference and evaluation tools.
- [WhisperX](https://github.com/m-bain/whisperX) - Whisper transcription with word-level alignment and speaker diarization integration.
- [Montreal Forced Aligner](https://github.com/MontrealCorpusTools/Montreal-Forced-Aligner) - Align recordings with transcripts using acoustic models and pronunciation dictionaries.

## Real-time speech and voice agents

- [Moshi](https://github.com/kyutai-labs/moshi) - Full-duplex spoken dialogue research with streaming speech-text models and the Mimi codec.
- [Delayed Streams Modeling](https://github.com/kyutai-labs/delayed-streams-modeling) - Streaming speech-to-text and text-to-speech models with inference implementations.
- [Pipecat](https://github.com/pipecat-ai/pipecat) - Python framework for building real-time voice pipelines with speech and language model services.
- [LiveKit Agents](https://github.com/livekit/agents) - Voice-agent framework for connecting speech pipelines to real-time audio sessions.

## Training toolkits and recipes

- [SpeechBrain](https://github.com/speechbrain/speechbrain) - PyTorch toolkit with recipes for speech recognition, synthesis, speaker tasks and enhancement.
- [ESPnet](https://github.com/espnet/espnet) - End-to-end speech toolkit with reproducible training recipes and pretrained models.
- [WeNet](https://github.com/wenet-e2e/wenet) - Speech recognition toolkit for training and deploying streaming and non-streaming systems.
- [NeMo Speech](https://github.com/NVIDIA-NeMo/Speech) - Training and fine-tuning tools for speech recognition, synthesis and speaker tasks.
- [icefall](https://github.com/k2-fsa/icefall) - Speech recognition training recipes built around PyTorch and k2.

## Evaluation

- [JiWER](https://github.com/jitsi/jiwer) - Word and character error metrics with configurable transcript normalization.
- [Evaluate](https://github.com/huggingface/evaluate) - Evaluation library for loading metrics and running model evaluations, including speech tasks.
- [speech-to-text-benchmark](https://github.com/modulate-ai/speech-to-text-benchmark) - Reproducible benchmark that scores nine speech-to-text models from seven engines on the same audio, with WER, latency and cost per audio hour. Small samples, so read the numbers as indicative.

## Related ATC lists

- [Awesome Audio Understanding & Generation](https://github.com/audio-technology-club/awesome-audio-understanding-generation).
- [Awesome Audio DSP](https://github.com/audio-technology-club/awesome-audio-dsp).
- [Awesome Spatial Audio](https://github.com/audio-technology-club/awesome-spatial-audio).
- [Awesome Computational Acoustics](https://github.com/audio-technology-club/awesome-computational-acoustics).
- [Awesome Audio Datasets](https://github.com/audio-technology-club/awesome-audio-datasets).
- [Awesome Audio Research Tools](https://github.com/audio-technology-club/awesome-audio-research-tools).

## Contributing

Suggest a resource or fix an entry through an issue or pull request. See [CONTRIBUTING.md](CONTRIBUTING.md).

Project links and public repository status reviewed on 2026-12-11. Model weights, code and datasets may have separate licenses and access requirements.

## License

The list text is [CC0-1.0](LICENSE). Linked projects retain their own licenses.
