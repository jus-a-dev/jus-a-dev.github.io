---
layout: page
title: "KaalDarshi: ESP32 desk clock"
description: "A desk clock with temperature and humidity on two LED matrices"
img: assets/img/6.jpg
importance: 3
category: fun
github: https://github.com/jus-a-dev/KaalDarshi
---

An ESP32 clock that drives two daisy-chained 8x8 MAX7219 matrices over SPI with a custom 3x5 pixel font. Non-blocking `millis()` scheduling combines a drift-safe 1 Hz clock, DHT11 polling with fallback to the last good reading, and a clock/weather display that rotates every 5 seconds.
