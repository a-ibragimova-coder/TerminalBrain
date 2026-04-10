# MoodSynth

An AI-driven ambient sound generator that converts text moods into synthesizer parameters and produces audio.

# Overview

MoodSynth uses a local LLM (Ollama with Qwen2.5) to intelligently map emotional descriptions to synthesizer parameters, then generates and plays ambient audio that matches the vibe.

# Requirements

- **Ollama** installed and running ([ollama.com](https://ollama.com))
- **Qwen2.5:3b** model pulled: `ollama pull qwen2.5:3b`
- Python 3.8+
- Dependencies: `numpy`, `sounddevice`

# Installation

```bash
pip install numpy sounddevice
```
## Usage

Enter a mood description and MoodSynth will:
1. Ask the LLM to generate synth parameters
2. Synthesize 5 seconds of audio
3. Play the sound

## Features

- LLM-powered parameter generation from mood text
- Multiple waveforms (sine, square, triangle, sawtooth, noise, pulse)
- Reverb and harmonic layering
- Envelope shaping (attack/release)
- Tempo-based amplitude modulation