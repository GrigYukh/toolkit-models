# toolkit-models

Speech models for the Toolkit head-unit app (offline voice assistant). The app downloads them on
its «Голос → Модели» screen; nothing here is needed to build the app.

Every release asset is named `<pack>__<file>`; `models.json` lists packs, sizes and SHA-256.
For offline install, copy the assets to a USB stick (root or `Toolkit/models/`) or to
`/sdcard/Toolkit/models/` and press «Импорт с флешки».

| Pack | Contents | Source | Licence |
|---|---|---|---|
| asr-small | streaming Russian recognizer, int8, + bpe.vocab for hotwords | [alphacep/vosk-model-small-streaming-ru](https://huggingface.co/alphacep/vosk-model-small-streaming-ru) via [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx/releases/tag/asr-models) | Apache-2.0 |
| asr-giga | GigaAM v4 ru-en RNN-T with punctuation, int8 encoder | [salute-developers/GigaAM](https://github.com/salute-developers/GigaAM) via sherpa-onnx | MIT |
| tts-vosk | Vosk TTS ru 0.7 multi (3 female, 2 male voices), `dict.bin` = its stress dictionary in a compact binary form | [alphacep/vosk-tts](https://github.com/alphacep/vosk-tts), [alphacephei.com](https://alphacephei.com/vosk/models) | Apache-2.0 (licence of the vosk-tts project; the 0.7 archive itself names none) |

Files are redistributed unchanged except: `bpe.vocab` (exported from the model's `bpe.model`) and
`dict.bin` (converted from the Vosk `dictionary`, most probable pronunciation per word). Scripts:
`tools/models/` in the app repository.

Copyright of the models belongs to their authors (Alpha Cephei Inc.; SberDevices / salute-developers;
the sherpa-onnx project for the ONNX exports).
