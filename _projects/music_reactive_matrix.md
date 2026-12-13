---
layout: page
title: "Music-reactive LED matrix"
description: "Real-time audio spectrum on an ESP32 and an 8x8 LED matrix"
img: assets/img/9.jpg
importance: 2
category: fun
github: https://github.com/jus-a-dev/music-reactive-matrix
---

A Python program computes an FFT spectrum of the audio (Hann window, 8 log-spaced bands, dB normalisation) and streams it over a framed 10-byte serial protocol to **ESP32** firmware driving a MAX7219 matrix. The firmware adds exponential smoothing, peak-hold decay and three auto-rotating animations.

## Stack

`Python` · `NumPy` · `SciPy` · `ESP32` · `Arduino C++`
