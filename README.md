# Lean Memo models

Model files that [Lean Memo](https://leanmemo.com) downloads once, so that transcription then runs on your Mac without a network connection.

This repository holds no code. The files are unmodified copies of the upstream files named below, published as release assets so the app has one stable download address and can verify each file by its SHA-256.

## Release `models-1`

| File | Size | SHA-256 | Upstream | Licence |
|---|---|---|---|---|
| `ggml-large-v3-turbo-q8_0.bin` | 874,188,075 bytes | `317eb69c11673c9de1e1f0d459b253999804ec71ac4c23c17ecf5fbe24e259a1` | [ggerganov/whisper.cpp on Hugging Face](https://huggingface.co/ggerganov/whisper.cpp/blob/main/ggml-large-v3-turbo-q8_0.bin): OpenAI Whisper large-v3-turbo, converted to ggml and quantised to 8 bits by the whisper.cpp project | MIT (model: OpenAI; conversion: the ggml authors) |
| `ggml-silero-v5.1.2.bin` | 885,098 bytes | `29940d98d42b91fbd05ce489f3ecf7c72f0a42f027e4875919a28fb4c04ea2cf` | [ggml-org/whisper-vad on Hugging Face](https://huggingface.co/ggml-org/whisper-vad/blob/main/ggml-silero-v5.1.2.bin): Silero VAD v5.1.2, converted to ggml by the whisper.cpp project | MIT (Silero Team) |

The SHA-256 values equal the ones Hugging Face reports for the upstream files.

## Verify a download

```sh
shasum -a 256 ggml-large-v3-turbo-q8_0.bin ggml-silero-v5.1.2.bin
```

## Licences

The licence texts are in [`LICENSES/`](LICENSES):

- `whisper-model-MIT.txt`: OpenAI Whisper (the model weights)
- `whisper.cpp-MIT.txt`: whisper.cpp (the ggml conversion)
- `silero-vad-MIT.txt`: Silero VAD

Lean Memo itself is published separately by ILO Applications S.L.
