# Speech Processing

Lab notebooks on analysing speech signals in Python, from basic waveform handling to phoneme segmentation and pitch estimation.

| Lab | Topic | Notebooks |
|---|---|---|
| 01 | Reading audio, normalisation, amplitude and energy | [Notebook](lab-01-audio-basics.ipynb) |
| 02–03 | Speech recognition with Wav2Vec2, phoneme segmentation, voicing analysis | [Main](lab-02-03-phoneme-segmentation.ipynb) · [Alternative](lab-02-03-phoneme-segmentation-alt.ipynb) |
| 04 | Short-time energy, zero-crossing rate, autocorrelation, AMDF, pitch estimation | [Main](lab-04-short-time-features.ipynb) · [Alternative](lab-04-short-time-features-alt.ipynb) |

## Running

The notebooks were written for Google Colab. To run them elsewhere:

```bash
pip install numpy matplotlib librosa soundfile torch torchaudio transformers g2p_en
```

Audio files are not included. Some notebooks use a clip from the [LJ Speech dataset](https://keithito.com/LJ-Speech-Dataset/) and one uses a personal recording. Update the file paths to point to your own audio.
