# spore-models

Stem separation models for **Spore**, the groovebox app for Android by Infernal Racket.

Spore downloads these once, the first time you use STEMS, checks each file against the SHA-256 below, and from then on separates stems fully offline on the phone.

## What's here

The files are in the [v1](v1) folder. They are Meta's **Hybrid Transformer Demucs v4** models, converted to ONNX for ONNX Runtime with the STFT and iSTFT left out (Spore does those itself, exactly as Demucs does). The weights are unchanged, stored in 16-bit floats as Meta's own files are; the model computes in 32-bit.

| File | Demucs model | Gives | Used for |
|---|---|---|---|
| `six.onnx` | `htdemucs_6s` | drums, bass, other, vocals, guitar, piano | Fast mode; in Best mode, guitar and piano out of the specialists' Other |
| `ft_drums.onnx` | `htdemucs_ft`, drums | drums | Best mode |
| `ft_bass.onnx` | `htdemucs_ft`, bass | bass | Best mode |
| `ft_other.onnx` | `htdemucs_ft`, other | other | Best mode |
| `ft_vocals.onnx` | `htdemucs_ft`, vocals | vocals | Best mode |

Each takes a 7.8 s stereo chunk at 44.1 kHz: inputs `mix` [1, 2, 343980] and `mag` [1, 4, 2048, 336] (the complex spectrogram as channels), outputs `spec` [1, S, 4, 2048, 336] and `wave` [1, S, 2, 343980]. A stem is the iSTFT of `spec` plus `wave`.

Checked against Demucs itself: the same audio separated by Spore's engine and by Demucs in PyTorch matches to within rounding (over 100 dB apart).

## SHA-256

```
1a6321d8e25d95d14ae83991373ac2be06397a9d3968b8023f24f30c248b0079  six.onnx  (59965564 bytes)
a99e2b36cf025d0b015542bd89e2a1be308496f3517910ad2c92aef73f2b5e32  ft_drums.onnx  (90561420 bytes)
fafa194fc654409051c2d70d724646d855b871a56e986e408dac40dcbdeea8fb  ft_bass.onnx  (90561420 bytes)
b4c2b4796a7a520f55e3dd20110bc6ec8514a4ad5ca2f264b2632f63987158d0  ft_other.onnx  (90561420 bytes)
51005f8fa6ae494651de386d350754bc18abf5713b5b7ac30580b32259b00f07  ft_vocals.onnx  (90561420 bytes)
```

## Licence

The models are by Meta Platforms, Inc. and affiliates, from [facebookresearch/demucs](https://github.com/facebookresearch/demucs). Converted for Spore; no training or changes to the weights.

**Demucs's code** is under the MIT licence (see [LICENSE-demucs.txt](LICENSE-demucs.txt)), but **the trained models are not covered by it**. Their author has said the weights are provided only for scientific purposes ([demucs issue 327](https://github.com/facebookresearch/demucs/issues/327)): they were trained partly on MUSDB18-HQ, which is for research and education only, and the six-stem model on Meta's own data, likely under a non-commercial licence. So these files are for research and personal use, not for commercial use or sale.

Rouard, Massa and Défossez, *Hybrid Transformers for Music Source Separation*, ICASSP 2023.
