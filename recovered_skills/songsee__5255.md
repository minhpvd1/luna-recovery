---
name: songsee
description: >
  Audio spectrograms and features (mel, chroma, MFCC) via CLI. Analyze
  audio files for music information retrieval. Triggers on 'spectrogram',
  'audio analysis', 'mel spectrogram', 'audio features'.
version: 1.1.0
lifecycle: active
tags: [audio, spectrogram, mlp, music, analysis]
related_skills: [ai-music, whisper, audiocraft]
tier: 3
priority: 50
pinned: false---

# Songsee — Audio Analysis CLI

Audio spectrograms and feature extraction for music information retrieval.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: songsee


## Setup

```bash
pip install librosa matplotlib soundfile
```

## Features

| Feature | Description | Use Case |
|---------|-------------|----------|
| Mel Spectrogram | Frequency-time-energy plot | Visual audio analysis |
| Chroma | Pitch class distribution | Key detection, chord analysis |
| MFCC | Timbral features | Instrument classification |
| Onset Detection | Note/beat boundaries | Tempo analysis |
| Spectral Centroid | "Brightness" of sound | Genre classification |

## Usage

### Generate Mel Spectrogram

```python
import librosa
import librosa.display
import matplotlib.pyplot as plt
import numpy as np

# Load audio
y, sr = librosa.load('audio.mp3', sr=22050)

# Mel spectrogram
mel = librosa.feature.melspectrogram(y=y, sr=sr, n_mels=128)
mel_db = librosa.power_to_db(mel, ref=np.max)

# Plot
plt.figure(figsize=(12, 4))
librosa.display.specshow(mel_db, sr=sr, x_axis='time', y_axis='mel')
plt.colorbar(format='%+2.0f dB')
plt.title('Mel Spectrogram')
plt.tight_layout()
plt.savefig('spectrogram.png', dpi=150)
print('✅ Saved spectrogram.png')
```

### Extract Features

```python
import librosa
import json

y, sr = librosa.load('audio.mp3', sr=22050)

features = {
    'duration': librosa.get_duration(y=y, sr=sr),
    'tempo': float(librosa.beat.tempo(y=y, sr=sr)[0]),
    'chroma_mean': librosa.feature.chroma_stft(y=y, sr=sr).mean(axis=1).tolist(),
    'mfcc_mean': librosa.feature.mfcc(y=y, sr=sr, n_mfcc=13).mean(axis=1).tolist(),
    'spectral_centroid': float(librosa.feature.spectral_centroid(y=y, sr=sr).mean()),
    'zero_crossing_rate': float(librosa.feature.zero_crossing_rate(y).mean()),
}

print(json.dumps(features, indent=2))
```

### Onset Detection

```python
import librosa

y, sr = librosa.load('audio.mp3')
onset_frames = librosa.onset.onset_detect(y=y, sr=sr)
onset_times = librosa.frames_to_time(onset_frames, sr=sr)
print(f'Found {len(onset_times)} onsets')
print(f'Average tempo: {len(onset_times) / librosa.get_duration(y=y, sr=sr) * 60:.0f} BPM')
```

## CLI Wrapper

```bash
#!/bin/bash
# songsee — quick audio analysis
AUDIO="$1"

python3 -c "
import librosa, json, sys
y, sr = librosa.load('$AUDIO', sr=22050)
features = {
    'file': '$AUDIO',
    'duration': f'{librosa.get_duration(y=y, sr=sr):.1f}s',
    'tempo': f'{librosa.beat.tempo(y=y, sr=sr)[0]:.0f} BPM',
    'key': ['C','C#','D','D#','E','F','F#','G','G#','A','A#','B'][librosa.feature.chroma_stft(y=y, sr=sr).mean(axis=1).argmax()],
}
print(json.dumps(features, indent=2))
"
```

## Quick Analysis Script

```python
import librosa
import json

def analyze_audio(filepath: str) -> dict:
    y, sr = librosa.load(filepath, sr=22050)
    
    features = {
        "duration": f"{librosa.get_duration(y=y, sr=sr):.1f}s",
        "tempo": f"{librosa.beat.tempo(y=y, sr=sr)[0]:.0f} BPM",
        "key": ["C","C#","D","D#","E","F","F#","G","G#","A","A#","B"][
            librosa.feature.chroma_stft(y=y, sr=sr).mean(axis=1).argmax()
        ],
        "spectral_centroid": f"{librosa.feature.spectral_centroid(y=y, sr=sr).mean():.0f} Hz",
        "zero_crossing_rate": f"{librosa.feature.zero_crossing_rate(y).mean():.4f}",
    }
    return features
```

## Pitfalls

1. **File format** — librosa supports mp3, wav, ogg, flac. NOT m4a (convert with ffmpeg first).
2. **Sample rate** — default 22050 Hz. Use `sr=44100` for higher quality analysis.
3. **Long files** — analyzing 10+ minute files uses significant RAM. Load with `offset` and `duration` to analyze segments.
4. **Tempo detection** — may be off by 2x (half-time/double-time). Check both `tempo` and `tempo*2`.
5. **Key detection** — chroma-based key detection is ~70% accurate. Use as hint, not ground truth.
- **Format compatibility** — not all players support all codecs. Test target format before batch conversion.
- **Large file handling** — stream instead of loading entire file into memory.

## Verification

```bash
# Check librosa
python3 -c "import librosa; print(f'✅ librosa: {librosa.__version__}')" 2>/dev/null || echo "⚠️ librosa: not installed"

# Check matplotlib
python3 -c "import matplotlib; print(f'✅ matplotlib: {matplotlib.__version__}')" 2>/dev/null || echo "⚠️ matplotlib: not installed"
```

## Cross-References

- ai-music — music generation (complementary)
- whisper — speech recognition (different audio analysis)

## Integration

- Works with other skills in the same category
- Can be chained with related workflows



## Examples

```bash
# Trigger: skill_view(name='songsee')
# Category: media
# Follow numbered steps, verify after each major step

# Usage
skill_view songsee
# Apply pattern
# Verify result
```
