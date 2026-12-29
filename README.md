# Laser Link

Sends music, text and Morse code through the air on a laser beam.

[![Laser Link front page](images/cover.webp)](https://harris-py.github.io/projects/laser-link.html)

A physics project in free-space optical communication.

![The receiver page with simulated signal data](images/laser.webp)

*The receiver page with simulated signal data.*

## How it works

1. **Send.** One ESP32 changes the brightness of a laser.
2. **Receive.** A light sensor reads the beam through a lens and filter that block room light.
3. **Rebuild.** A second ESP32 turns the signal back into sound or text.
4. **Measure.** A web page shows signal strength and the error rate.

**Built with** C++, ESP32 and analog electronics.

## Limits

- The laser and the sensor must point at each other with a clear path.
- The picture uses simulated data, not a real reading.

## Source code

The source is not public yet. This repository holds only the description and pictures, so there is nothing to install.

Questions: m.haris2124@gmail.com
