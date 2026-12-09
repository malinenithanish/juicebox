# Firmware / software

Juicebox has no microcontroller and no custom PCB, so there is no firmware to flash. Power is handled by an off-the-shelf ATX breakout board: the front latching button switches the supply's PS_ON signal, and the breakout's 12V terminals feed the USB-C PD module.

All of the software runs on the Dell Latitude 5320 motherboard:

| Layer | What runs |
| --- | --- |
| OS | Ubuntu Server 24.04 LTS |
| GPU driver | NVIDIA driver 580 (the proprietary one) for the Tesla V100. Ollama brings its own CUDA 12 libraries |
| AI server | [Ollama](https://ollama.com), serving models over the local network on port 11434 |
| Model | `qwen3:14b` (about 9 GB, fits fully in the V100's 16 GB) |

## Setup

Do this once, with a monitor and keyboard plugged into the 5320 board.

### 1. BIOS

Press F2 at boot. The first boot needs the 5320's power button board plugged in, because the board won't start on its own until Wake on AC is on.

| Setting | Set to | Why |
| --- | --- | --- |
| Power Management > AC Behavior > Wake on AC | On | The board starts by itself when the power supply turns on |
| Warnings and Errors | Continue on Warnings | Boots without a keyboard or screen |
| Adapter warnings | Off | The PD module isn't a Dell charger |
| Primary Battery Charge Configuration | Primarily AC Use | The battery lasts longer always plugged in |
| USB boot support | On | The SSD is on a USB-C adapter |
| Secure Boot | Off | Lets the NVIDIA driver load |

### 2. Ubuntu

1. Install Ubuntu Server 24.04 onto the SSD. Set the hostname to `juicebox`.
2. Install SSH and Avahi (Avahi lets other devices find the box at `juicebox.local`):

   ```
   sudo apt install openssh-server avahi-daemon
   ```

3. Turn sleep off. If the board sleeps, the V100 gets cut off and Ollama crashes:

   ```
   sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
   ```

### 3. NVIDIA driver

Driver 580 is the last driver branch that supports the V100. Use the regular package, not `nvidia-driver-580-open`: the open version doesn't support the V100.

```
sudo apt install nvidia-driver-580
sudo reboot
nvidia-smi        # should list a Tesla V100 with 16 GB
```

If `nvidia-smi` doesn't see the card, check that the riser is seated at both ends and the GPU's 8-pin power is plugged in.

### 4. Ollama

```
curl -fsSL https://ollama.com/install.sh | sh
sudo systemctl edit ollama
```

In the editor that opens, add these lines, then save:

```
[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"
Environment="OLLAMA_KEEP_ALIVE=-1"
```

`OLLAMA_HOST` lets other devices on your network reach it. `OLLAMA_KEEP_ALIVE=-1` keeps the model loaded on the GPU so answers start right away.

```
sudo systemctl daemon-reload
sudo systemctl restart ollama
ollama pull qwen3:14b
ollama run qwen3:14b "hi"
ollama ps         # PROCESSOR should say 100% GPU
```

The install script already sets Ollama to start on boot.

### 5. Check from another device

From a laptop on the same network:

```
curl http://juicebox.local:11434/api/tags
```

It should list `qwen3:14b`. Only use this on your home network, and don't forward port 11434 on your router: anyone who can reach that port can use the box.
