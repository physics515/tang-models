# tang-models

Files the Tang launcher downloads when a user turns on **Smart topics** (on-device sentence
embeddings for topic grouping and "More like this"). Nothing else lives here.

Each release is pinned: the app checks every file against a SHA-256 compiled into it.

## smart-topics-v1

| File | Bytes | SHA-256 | Source · licence |
|---|---|---|---|
| `model_qint8_arm64.onnx` | 23026053 | `4278337fd0ff3c68bfb6291042cad8ab363e1d9fbc43dcb499fe91c871902474` | [sentence-transformers/all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) (`onnx/model_qint8_arm64.onnx`) · Apache-2.0 |
| `model_quint8_avx2.onnx` (desktop x86-64 builds) | 23046789 | `b941bf19f1f1283680f449fa6a7336bb5600bdcd5f84d10ddc5cd72218a0fd21` | same repository (`onnx/model_quint8_avx2.onnx`) · Apache-2.0 |
| `tokenizer.json` | 466247 | `be50c3628f2bf5bb5e3a7f17b1f74611b2561a3a27eeab05e5aa30f411572037` | same repository · Apache-2.0 |
| `libonnxruntime.so` | 18214224 | `999ecfdb5b5a13e4097487773b6d71ce8a075408a237daab072e8f5e817bd78e` | ONNX Runtime 1.22, arm64-v8a, from Microsoft's `com.microsoft.onnxruntime:onnxruntime-android` AAR · MIT |

The files are unmodified copies of the upstream artifacts. See `LICENSES.md`.
