# Juicebox

Juicebox is a small 3D-printed box that runs AI models on your own desk instead of in the cloud. Inside is a repurposed Dell Latitude 5320 laptop motherboard driving a Tesla V100 GPU, sized for people getting into AI who want to run models up to about 32B parameters at home.

Built for [Hack Club Fallen](https://fallen.hackclub.com).

## What it is and how to use it

Juicebox is a local AI server. You plug it in, it boots on its own, and you talk to the AI models on it from your laptop or phone over your home network. Nothing you type leaves the box.

<!-- TODO (Thanish): check each step against how the build actually works -->

1. **Plug it in.** Connect the power cord to the back of the box and an Ethernet cable from your router to the RJ45 port on the back.
2. **Press the front button.** Our power board switches on the ATX power supply and starts the laptop motherboard. The front fan spins up.
3. **Wait for it to boot.** The board starts the AI software (Ollama) and loads a model onto the V100's 16 GB of memory.
4. **Open it from another device.** On a laptop on the same network, open the Juicebox address in a browser or chat app and start asking questions.
5. **Turn it off.** Press the front button again to shut it down.

At Maker Faire, someone would walk up, press the button, and type a question into a laptop next to it, then watch the answer come from the box sitting in front of them.

## Why I made it

<!-- TODO (Thanish): write this  The problem it solves, what got me interested, what i wanted to learn. -->

## Design

**Onshape CAD:** <!-- TODO: paste the Onshape link (link sharing set to view only). The assembly includes the electronics as placeholder blocks. -->

### Full 3D assembly
![Assembly](images/assembly.png)

| Front | Top | Side |
| --- | --- | --- |
| ![Front](images/view-front.png) | ![Top](images/view-top.png) | ![Side](images/view-side.png) |

### Exploded view
<!-- ![Exploded view](images/exploded.png) -->

### Section view
<!-- ![Section view](images/section.png) -->

### PCB

<!-- TODO: add images/pcb.png from KiCad's PCB editor once the power board files are in pcb/ -->
<!-- ![PCB](images/pcb.png) -->

Juicebox has one custom board: a 90 x 60 mm power board that sits on four 5 mm posts in the floor of the case. It takes the ATX supply's 24-pin cable, handles the power button and the PSU's turn-on signal, and feeds the rest of the system.

Everything else is off-the-shelf:

| Part | What it does |
| --- | --- |
| Dell Latitude 5320 motherboard | The computer: CPU, RAM, ports |
| Tesla V100 16 GB | Runs the AI models |
| M.2 to PCIe riser | Connects the V100 to the board's M.2 slot |
| ATX power supply | Powers everything |
| USB-C PD module | Feeds power to the laptop board |
| SSD + RTL9210B adapter | Storage for the OS and models |
| 5320 battery + cable | Backup power for the board |
| 5320 heatsink + CPU fan | Cools the CPU |
| 120 mm fan | Pulls air in the front |
| Ethernet adapter + RJ45 panel extension | Network port on the back panel |
| Front button | Turns it on and off |

### Schematic / wiring diagram

<!-- TODO: replace with images/schematic.png (KiCad schematic of the power board) or a photo of a hand-drawn diagram. Check every line below. -->
<!-- ![Schematic](images/schematic.png) -->

```mermaid
flowchart LR
    wall[Wall outlet] --> psu[ATX PSU]
    psu -- 24-pin --> pb[Power board]
    button[Front button] --> pb
    pb -- PS_ON --> psu
    pb --> pd[PD module]
    pd -- USB-C power --> mb[Dell 5320 board]
    psu -- PCIe power --> gpu[Tesla V100]
    mb -- M.2 slot --> riser[M.2 to PCIe riser] --> gpu
    batt[Battery] -- F8YTT cable --> mb
    mb -- USB --> ssd[SSD on RTL9210B]
    mb -- USB --> eth[Ethernet adapter] --> rj45[RJ45 on back panel]
    mb --> cpufan[CPU fan]
    psu --> fan[120 mm front fan]
```

### Render (optional)
<!-- ![Render](images/render.png) -->

## Repo layout

| Folder / file | What's in it |
| --- | --- |
| `cad/step/` | STEP file for every part I modeled |
| `pcb/` | KiCad project (`.kicad_pro`, `.kicad_sch`, `.kicad_pcb`, `.kicad_prl`) and `gerbers.zip` |
| `firmware/` | Firmware source |
| `images/` | Screenshots and photos used in this README |
| `bom.csv` | Bill of materials, with a link for every part |

## Build (for the build submission)

**Demo video:** <!-- link -->

<!-- Photos of the finished Juicebox -->
