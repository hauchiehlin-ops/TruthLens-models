# TruthLens-models

Public model files and the remote model catalog for the TruthLens app.
This repository holds no application source code.

- `model_catalog.json`: the app fetches this file at startup to learn about new or updated models.
- Releases: the model files themselves (ONNX INT8 + tokenizer). The app checks every download against the sha256 in the catalog.

Only models that may be redistributed commercially are published here.

## Models (release `v1`)

| File | Role | License |
|------|------|---------|
| `aigc_detector_zhv3_int8.onnx` / `aigc_detector_zhv3_tokenizer.json` | Chinese AI-text detector | Apache-2.0 (upstream `yuchuantian/AIGC_detector_zhv3`) |
| `en_detector_commercial_int8.onnx` / `en_detector_commercial_tokenizer.json` | English AI-text detector | Apache-2.0 base model, trained on DACTYL (MIT) + MAGE (Apache-2.0) |
| `en_adversarial_commercial_int8.onnx` / `en_adversarial_commercial_tokenizer.json` | English rewrite/evasion detector | Apache-2.0 base model, trained on RAID (MIT) + DACTYL (MIT) |
| `qwen05b_ppl_int8.onnx` / `qwen05b_ppl_tokenizer.json` | Perplexity language model | Apache-2.0 (upstream `Qwen/Qwen2.5-0.5B`, not fine-tuned) |

## Models (release `v2`)

| File | Role | License |
|------|------|---------|
| `multilingual_detector_int8.onnx` (tokenizer: `v1/en_detector_commercial_tokenizer.json`) | AI-text detector for ar, de, es, fr, pt, ru | Apache-2.0 base model, trained on commercially licensed data (see `NOTICE-TruthLens-multilingual-detector.txt`) |

See the `NOTICE-*.txt` files for attribution and modification notes.

## Updating the catalog

Edit `model_catalog.json` and push to `main`. Installed apps pick up the change at their next launch; no app update is needed.
Upload new model files to a new release tag first, and put their URL, size and sha256 into the catalog.
