# Arduino & Python Projects

A collection of small learning projects exploring microcontrollers, sensors, serial communication and Python programming.

## Projects

| Project | Description |
| --- | --- |
| [Voltage measurement](voltage-measurement-system/) | Arduino analogue readings, serial handshake, average and RMS calculations, and live signal plotting in Python. |
| [Light sensor](light-sensor/) | Reads a light sensor through Arduino and classifies readings in Python using a threshold. |
| [Morse code](morse-code-system/) | Encodes and decodes text in Python and demonstrates LED signalling with Arduino. |

## Getting started

- Arduino IDE and a compatible Arduino board
- Python 3
- Python packages: `pyserial`, `numpy` and `matplotlib` (depending on the project)

Install the relevant packages with:

```bash
python -m pip install pyserial numpy matplotlib
```

Open the relevant project folder and consult its README and source files. Upload the corresponding Arduino sketch when hardware is required, then configure the Python script with the serial port for your computer.

## Notes

These projects are learning exercises. Some serial port names are hard-coded, and the Morse-code sender currently expects a module named `morsen` while the repository contains `morsen_aufgabe2.py`. That import needs to be aligned before using the sender. The original source files are preserved.

The voltage measurement example is intended for suitable low-voltage signals within the board's input specifications. It is not a calibrated measurement instrument.
