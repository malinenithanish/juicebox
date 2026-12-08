# Firmware / software

Juicebox has no microcontroller and no custom PCB, so there is no firmware to flash. Power is handled by an off-the-shelf ATX breakout board: the front latching button switches the supply's PS_ON signal, and the breakout's 12V terminals feed the USB-C PD module.

All of the software runs on the Dell Latitude 5320 motherboard:

| Layer | What runs |
| --- | --- |
| OS | <!-- TODO: which OS/version? --> |
| GPU driver | NVIDIA driver + CUDA for the Tesla V100 |
| AI server | [Ollama](https://ollama.com), serving models over the local network |
| Model | <!-- TODO: which model(s) you load by default --> |

## Setup

<!-- TODO: the actual steps you used, e.g. install the NVIDIA driver, install Ollama,
     set OLLAMA_HOST=0.0.0.0 so other devices on the network can reach it,
     pull a model, and make Ollama start on boot. -->
