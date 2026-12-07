# Assignment 1 on an Apple Silicon Mac

Use [README_aarch64.md](README_aarch64.md) for the questions, with the changes below.
Ignore its setup, Makefile-editing and dataset download steps; they are already handled.

## Setup

    xcode-select --install   # C++ compiler, if not already present
    brew install ispc

Then run `make` inside any `prog*/` directory.

## This machine (Apple M2 Pro)

| | Course machine (myth) | This Mac |
|---|---|---|
| Cores | 4 identical | 8 performance + 4 efficiency |
| Hardware threads per core | 2 | 1 (no hyper-threading) |
| SIMD register width | 256-bit (8 floats) | 128-bit (4 floats), NEON |
| ISPC target | `avx2-i32x8` | `neon-i32x8` (8-wide gang on 4-wide registers) |

Check yours with `sysctl hw.perflevel0.physicalcpu hw.perflevel1.physicalcpu`.

## Changes to the questions

- **Program 1:** measure 2 through 8 threads (the performance cores), then 12 and 16.
  Explain what changes once threads spill onto efficiency cores.
- **Program 3:** work out the ideal SIMD speedup from the table above, not from the
  "8-wide" wording. Don't treat the 32x figure as a target; report what you reach and why.
- **Program 4:** read "AVX2" as NEON, including the extra credit (`#include <arm_neon.h>`).
- **Program 5:** use this Mac's memory bandwidth in your analysis (Apple quotes 200 GB/s
  for M2 Pro).
- **Program 6:** the course dataset is only on Stanford machines, so generate a stand-in:

      cd prog6_kmeans
      make data                 # writes data.dat, about 770 MB
      make && ./kmeans
      python3 -m venv ../.venv
      ../.venv/bin/pip install -r requirements.txt
      ../.venv/bin/python plot.py

  It uses M=1,000,000, N=100, K=3, taken from the commented-out code in `main.cpp`.
  The real dataset may differ, so its timings and the 2.1x target may not carry over exactly.
  Save a copy of `end.log` and `end.png` before editing, to check your results against.

## Measuring

- Plug in the laptop, turn off Low Power Mode and close heavy apps.
- macOS does not let you pin threads to cores, so run each measurement several times.
- To view `.ppm` images: `open -a Preview mandelbrot-serial.ppm`. XQuartz is not needed.

## Hand-in

There is no Gradescope step. Keep your answers in a `writeup.md`.
