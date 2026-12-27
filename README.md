# Computa Wake Word (`microWakeWord`)

Custom `"computa"` (*com-pyoo-ta*) wake word training notebook and model files for **Home Assistant Voice Preview Edition** (ESPHome `micro_wake_word`).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/EUdds/computa-wake-word/blob/main/train_computa.ipynb)

## Files
- `computa.tflite` — Quantized streaming TensorFlow Lite wake word model.
- `computa.json` — ESPHome `micro_wake_word` v2 manifest.
- `train_computa.ipynb` — Google Colab (L4 GPU) training notebook based on `OHF-Voice/micro-wake-word`.

## Home Assistant Voice PE (ESPHome)
Add this to your adopted Voice PE YAML in ESPHome, run **Clean Build Files**, and install wirelessly:

```yaml
micro_wake_word:
  id: mww
  models:
    - model: https://raw.githubusercontent.com/EUdds/computa-wake-word/main/computa.json
      id: computa
```
