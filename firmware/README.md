# Firmware / software

Juicebox has no microcontroller, so there is no firmware to flash. The power board is just wiring and switching: the front button triggers the ATX supply's PS_ON signal, and the board hands power to the rest of the system.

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
