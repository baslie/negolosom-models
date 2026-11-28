# negolosom-models

Копии моделей распознавания речи, которые скачивает приложение «Не пиши голосовое!».
Приложение берёт файлы отсюда, а при сбое — из источника на Hugging Face по той же
закреплённой ревизии. Каждый файл оно сверяет по SHA-256, поэтому файлы здесь не меняются:
новая версия модели — новый Release.

Код приложения в этом репозитории не хранится. Авторские права и лицензии моделей —
у их авторов, ссылки на источники ниже.

## GigaAM v4 CTC e2e (int8)

Release [`gigaam-v4-ctc-int8-2026-11-27`](https://github.com/baslie/negolosom-models/releases/tag/gigaam-v4-ctc-int8-2026-11-27) · лицензия MIT · источник: https://huggingface.co/ai-babai/gigaam-v4-onnx/tree/b383b237364db47ff2e0682cde51be5396c97b7b/ctc-e2e

| Файл | Размер | SHA-256 |
|---|---:|---|
| [`model.int8.onnx`](https://github.com/baslie/negolosom-models/releases/download/gigaam-v4-ctc-int8-2026-11-27/model.int8.onnx) | 230,9 МиБ | `0f61ec8ca69517cb68e24531c5000053b80ab84cf7071cc294571edfae493462` |
| [`tokens.txt`](https://github.com/baslie/negolosom-models/releases/download/gigaam-v4-ctc-int8-2026-11-27/tokens.txt) | 843 байт | `c6a37fab667d53c37e66835c90083808daa116c3993c5e93ce518b5a3896de6e` |

## Whisper small (int8, sherpa-onnx)

Release [`whisper-small-int8-2024-07-13`](https://github.com/baslie/negolosom-models/releases/tag/whisper-small-int8-2024-07-13) · лицензия MIT · источник: https://huggingface.co/csukuangfj/sherpa-onnx-whisper-small/tree/8f3c18b358db4d1f2fc1eae49d75cd20989e4309

| Файл | Размер | SHA-256 |
|---|---:|---|
| [`small-encoder.int8.onnx`](https://github.com/baslie/negolosom-models/releases/download/whisper-small-int8-2024-07-13/small-encoder.int8.onnx) | 107,2 МиБ | `4cbe7b22fa9026b843b60a68640c747de05bafb1a11b57edc0e66c232d9f33a9` |
| [`small-decoder.int8.onnx`](https://github.com/baslie/negolosom-models/releases/download/whisper-small-int8-2024-07-13/small-decoder.int8.onnx) | 250,1 МиБ | `acad50b5c782696e91b55914cc5ab4f756f1532f76e22aa6fc615f39fb69a8ee` |
| [`small-tokens.txt`](https://github.com/baslie/negolosom-models/releases/download/whisper-small-int8-2024-07-13/small-tokens.txt) | 816730 байт | `b34b360dbb493e781e479794586d661700670d65564001f23024971d1f2fa126` |
