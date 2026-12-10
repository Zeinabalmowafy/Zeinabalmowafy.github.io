---
title: "Whisper.cpp Benchmark Harness"
excerpt: "A cross-platform benchmarking tool for whisper.cpp that measures transcription speed, CPU/RAM usage, thermal behaviour, throttling, and word-error rate across a matrix of model configurations."
header:
  teaser: /assets/images/projects/whisper-benchmark.png
tags:
  - Python
  - Raspberry Pi
  - whisper.cpp
  - Speech-to-Text
  - Benchmarking
  - Edge Computing
  - Distributed Systems
order: 3
---

## Overview

A cross-platform benchmarking harness for [whisper.cpp](https://github.com/ggerganov/whisper.cpp) that runs a configurable matrix of model/argument combinations against a reference audio clip and produces structured performance reports. Designed to work equally well on a Raspberry Pi 3B+, Pi 5, Mac, or cloud VM, enabling meaningful hardware comparisons with a single config file.

This project was built as part of the [Lorefully](https://lorefully.com) distributed transcription cluster — used to profile whisper.cpp configurations before deploying them across a fleet of Raspberry Pi nodes.

## What It Measures

| Dimension | Metrics |
|---|---|
| **Speed** | Wall-clock seconds, RTF (Real-Time Factor), whisper's internal `total time` |
| **CPU** | Per-core % utilisation, aggregate process % (>100% = multi-core) |
| **Memory** | Peak RSS, minimum available system RAM, swap growth |
| **Temperature** | Start / average / peak core temperature during the run |
| **Throttling** | Under-voltage, thermal, and frequency-cap events — flags timing-invalid runs |
| **Accuracy** | WER and CER vs a reference transcript, with substitution/deletion/insertion breakdown |

## Key Components

### Benchmark Runner (`benchmark.py`)

Iterates through all entries in the `runs` matrix, spawning each whisper-cli process while concurrently sampling CPU, RAM, and temperature. Results are written to a timestamped output directory containing:

- `report.md` — human-readable comparison table
- `results.csv` — spreadsheet-friendly output
- `results.jsonl` — full per-run detail including stdout on failures
- `transcript_<run>.txt` — raw transcript output per run
- `environment.json` — machine snapshot (architecture, OS, memory)

### Audio Chunker (`split_silence.py`)

A silence-aware audio splitter for turning long recordings into duration-balanced chunks that cut at natural pauses — preventing words from being clipped mid-utterance. Supports two strategies for handling long silences (coffee breaks, session gaps):

| Strategy | Use case |
|---|---|
| `--trim-silence-over N` | Strip dead air from lectures before chunking |
| `--prefer-long-silence` | Use natural session breaks as chunk boundaries for conferences |

### One-Shot Pipeline (`transcribe_chunks.sh`)

Combines split → transcribe → stitch into a single command. Validates dependencies upfront, prints per-chunk progress, and reports total time and word count. Compatible with bash 3.2+ (macOS) and bash 5 (Raspberry Pi OS).

```bash
# Simplest usage — 4 chunks with defaults
./transcribe_chunks.sh -i lecture.wav

# Conference recording — cut at session breaks, fill to 6 chunks
./transcribe_chunks.sh -i conf.wav -n 6 --split-args "--prefer-long-silence"
```

## Interpreting Results

- **RTF < 1.0** — faster than real time; the model is viable for live or near-live transcription
- **swap_delta_mb > 0** — the run pushed into swap; on a Pi this means SD card thrash and the timing is not a fair benchmark — switch to a smaller or quantised model
- **throttled = YES** — firmware slowed the CPU during the run due to heat or under-voltage; discard that timing and rerun after the board cools
- **WER spike with repetition** — the `-nf` (no fallback) flag is likely the cause; the accuracy cost on hard clips can be significant

## Tech Stack

- **Language:** Python 3, Bash
- **Dependencies:** psutil, ffmpeg/ffprobe
- **Target hardware:** Raspberry Pi 3B+, Pi 5, x86 Linux, macOS
- **Model runtime:** whisper.cpp (ggml models)
- **Output formats:** Markdown, CSV, JSONL

## Role & Contributions

I designed and built the full harness — benchmark runner, audio chunker, and pipeline script — to support systematic evaluation of whisper.cpp performance across the Lorefully Raspberry Pi transcription cluster. The tooling directly informed model and configuration choices for the production deployment.
