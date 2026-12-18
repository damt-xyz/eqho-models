# Eqho model files

The speech-recognition model files that the Eqho Android app downloads on request. They are hosted here so the app does not depend on an individual's account elsewhere.

| In the app | Model | Release |
| :--- | :--- | :--- |
| English Flash | NVIDIA Parakeet TDT 110M (English) | [`english-flash-v1`](https://github.com/damt-xyz/eqho-models/releases/tag/english-flash-v1) |
| English Turbo | NVIDIA Parakeet TDT 0.6B v2 (English) | [`english-turbo-v1`](https://github.com/damt-xyz/eqho-models/releases/tag/english-turbo-v1) |
| European Turbo | NVIDIA Parakeet TDT 0.6B v3 (25 European languages) | [`european-turbo-v1`](https://github.com/damt-xyz/eqho-models/releases/tag/european-turbo-v1) |

Each release holds four files: `encoder.int8.onnx`, `decoder.int8.onnx`, `joiner.int8.onnx` and `tokens.txt`. The SHA-256 of every file is listed in [`SHA256SUMS.txt`](./SHA256SUMS.txt), and the app checks each file against its pinned SHA-256 before it uses it.

## Origin and licence

The models were created by NVIDIA and are licensed under [CC BY 4.0](./LICENSE). The files here are unchanged copies of the ONNX, int8-quantized conversions published by the [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) project. See [`NOTICE.md`](./NOTICE.md) for the attribution.

Maintained by damt.xyz and contributors. Questions: `support@damt.xyz`.
