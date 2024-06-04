# Initial Thoughts

`vits` and `xtts_v2` have both shown to be the best models, with `vctk` being one of if not _the_ best datasets for `vits`.

`vits` appears to beat `xtts_v2` when it comes to generation speed, yet sounds less dynamic, while `xtts_v2` sounds far more dynamic but may take 10 or so minutes to generate sound where `vits` may take seconds. All of this experimentation was done on systems _without_ `cuda`, though, so that may not be the case when better resources are available. `xtts_v2` sounds more naturally, but generally speaks at a slower pace with more pauses than `vits` with `vctk`. Voice `p288` in `vits` my speak a prompt in ~10 seconds with two pauses where `Annemarie Nele` in might speak the same prompt in around 15 seconds with three pauses in `xtts_v2`. 

`xtts_v2` requires a license for use through Coqui TTS, but the license seems questionable since Coqui is now defunct and is not clear whom to contact for it.

The backend for EasyNarrator, Coqui TTS, does not support SSML, which provides great syntax for adding emphasis, pitch, phrasing, etc rules for generated speech. The utilization for that generally requires cloud subscriptions to google or amazon. While great, you **must** be online to use it and you **must** pay for it, making it a poor out-of-the-box solution.

## The Backend

The backend of EasyNarrator's speech generation comes from [Coqui TTS](https://github.com/coqui-ai/TTS) at the moment. Most of the information right now comes directly from their now abandoned repo on github.

Understanding the following will allow for better understanding for the development of EasyNarrator:

### Spectrogram models

* Tacotron: [paper](https://arxiv.org/abs/1703.10135)
* Tacotron2: [paper](https://arxiv.org/abs/1712.05884)
* Glow-TTS: [paper](https://arxiv.org/abs/2005.11129)
* Speedy-Speech: [paper](https://arxiv.org/abs/2008.03802)
* Align-TTS: [paper](https://arxiv.org/abs/2003.01950)
* FastPitch: [paper](https://arxiv.org/pdf/2006.06873.pdf)
* FastSpeech: [paper](https://arxiv.org/abs/1905.09263)
* FastSpeech2: [paper](https://arxiv.org/abs/2006.04558)
* SC-GlowTTS: [paper](https://arxiv.org/abs/2104.05557)
* Capacitron: [paper](https://arxiv.org/abs/1906.03402)
* OverFlow: [paper](https://arxiv.org/abs/2211.06892)
* Neural HMM TTS: [paper](https://arxiv.org/abs/2108.13320)
* Delightful TTS: [paper](https://arxiv.org/abs/2110.12612)

### End-to-End Models

* ⓍTTS: [blog](https://coqui.ai/blog/tts/open_xtts)
* VITS: [paper](https://arxiv.org/pdf/2106.06103)
* 🐸 YourTTS: [paper](https://arxiv.org/abs/2112.02418)
* 🐢 Tortoise: [orig. repo](https://github.com/neonbjb/tortoise-tts)
* 🐶 Bark: [orig. repo](https://github.com/suno-ai/bark)

### Attention Methods

* Guided Attention: [paper](https://arxiv.org/abs/1710.08969)
* Forward Backward Decoding: [paper](https://arxiv.org/abs/1907.09006)
* Graves Attention: [paper](https://arxiv.org/abs/1910.10288)
* Double Decoder Consistency: [blog](https://erogol.com/solving-attention-problems-of-tts-models-with-double-decoder-consistency/)
* Dynamic Convolutional Attention: [paper](https://arxiv.org/pdf/1910.10288.pdf)
* Alignment Network: [paper](https://arxiv.org/abs/2108.10447)

### Speaker Encoder

* GE2E: [paper](https://arxiv.org/abs/1710.10467)
* Angular Loss: [paper](https://arxiv.org/pdf/2003.11982.pdf)

### Vocoders

* MelGAN: [paper](https://arxiv.org/abs/1910.06711)
* MultiBandMelGAN: [paper](https://arxiv.org/abs/2005.05106)
* ParallelWaveGAN: [paper](https://arxiv.org/abs/1910.11480)
* GAN-TTS discriminators: [paper](https://arxiv.org/abs/1909.11646)
* WaveRNN: [origin](https://github.com/fatchord/WaveRNN/)
* WaveGrad: [paper](https://arxiv.org/abs/2009.00713)
* HiFiGAN: [paper](https://arxiv.org/abs/2010.05646)
* UnivNet: [paper](https://arxiv.org/abs/2106.07889)

### Voice Conversion

* FreeVC: [paper](https://arxiv.org/abs/2210.15418)

## Spectrogram vs End-to-End

The list above separates spectrogram and End-to-End models. A spectrogram model is simply a stage that is generally part of a three stage cascade model, going from a Text Analysis stage, an Acoustic Modelling stage where the spectrogram model is employed, and finally a vocoder stage where the sound is synthesized from the acoustic modelling. An end-to-end model covers all three stages.

## Mobile Development

The python version of this will *not* be compatible with mobile devices, but [APKs](https://k2-fsa.github.io/sherpa/onnx/tts/apk.html) with these models are available for use.

## Additional Resources

* [NVIDIA Nemo](https://docs.nvidia.com/nemo-framework/user-guide/latest/nemotoolkit/tts/intro.html)
  * Provides useful information in the context of NVIDIA's Nemo AI framework