# Juicebox

Juicebox is a small 3D-printed box that runs AI models on your own desk instead of in the cloud. Inside is a repurposed Dell Latitude 5320 laptop motherboard driving a Tesla V100 GPU, sized for people getting into AI who want to run models up to about 32B parameters at home.

Built for [Hack Club Fallen](https://fallen.hackclub.com).

## What it is and how to use it

Juicebox is a local AI server. You plug it in, it boots on its own, and you talk to the AI models on it from your laptop or phone over your home network. Nothing you type leaves the box.

<!-- TODO (Thanish): check each step against how the build actually works -->

1. **Plug it in.** Connect the power cord to the back of the box and an Ethernet cable from your router to the RJ45 port on the back.
2. **Press the front button.** The ATX breakout board switches on the power supply and starts the laptop motherboard. The front fan spins up.
3. **Wait for it to boot.** The board starts the AI software (Ollama) and loads a model onto the V100's 16 GB of memory.
4. **Open it from another device.** On a laptop on the same network, open the Juicebox address in a browser or chat app and start asking questions.
5. **Turn it off.** Press the front button again to shut it down.

At Maker Faire, someone would walk up, press the button, and type a question into a laptop next to it, then watch the answer come from the box sitting in front of them.

## Why I made it

Many people are concerned with using AI as their chats and data privacy are violated and sent to the cloud. People don't know what and how their data is being used and where it goes. Using a local hosted ai model prevents data leaks as all the data stays on the local model, AKA the juicebox machine. Because local hosted ai boxes already exist for pros its a market that already exists, and also they are very expensive which isn't helpful for people trying to join the AI community. Using laptop boards and old V100 help keep the cost of the box down, allowing for most people to buy the juicebox introducing local host ai to more people. I learned a lot about local hosting ai in this project, especially about the hardware components.

## Design

**Onshape CAD:** [Juicebox v2 in Onshape](https://cad.onshape.com/documents/b157f8902832eace48c8819a/w/8a964d939c4fc54f276c1c52/e/320fbd4d40ae2cc6071e9ac0?renderMode=0&uiState=6b178453066fad1710d64e39)

### Full 3D assembly
![Assembly](images/assembly.png)

| Front | Top | Side |
| --- | --- | --- |
| ![Front](images/view-front.png) | ![Top](images/view-top.png) | ![Side](images/view-side.png) |

### Exploded view
<!-- ![Exploded view](images/exploded.png) -->

### Section view
<!-- ![Section view](images/section.png) -->

### Electronics

Juicebox has no custom PCB. Every board is off-the-shelf. An ATX 24-pin breakout board sits on posts in the floor of the case: it takes the power supply's 24-pin cable, the front latching button switches the PSU's PS_ON signal, and its 12V screw terminals feed the USB-C PD module that powers the laptop board.


| Part | What it does |
| --- | --- |
| Dell Latitude 5320 motherboard | The computer: CPU, RAM, ports |
| Tesla V100 16 GB | Runs the AI models |
| M.2 to PCIe riser | Connects the V100 to the board's M.2 slot |
| ATX power supply | Powers everything |
| ATX 24-pin breakout board | Turns the PSU on and gives 12V screw terminals |
| USB-C PD module | Turns 12V into USB-C power for the laptop board |
| SSD + RTL9210B adapter | Storage for the OS and models |
| 5320 battery + cable | Backup power for the board |
| 5320 heatsink + CPU fan | Cools the CPU |
| 120 mm fan | Pulls air in the front |
| Ethernet adapter + RJ45 panel extension | Network port on the back panel |
| Front latching button | Turns it on and off |

### Schematic / wiring diagram

<!-- TODO (Thanish): check every wire against the real build before the first power-on -->
![Wiring diagram](images/wiring.png)

### Render (optional)
<!-- ![Render](images/render.png) -->

## Repo layout

| Folder / file | What's in it |
| --- | --- |
| `cad/step/` | STEP file for every part I modeled |
| `firmware/` | Software setup notes (there's no firmware) |
| `images/` | Screenshots and photos used in this README |
| `bom.csv` | Bill of materials, with a link for every part |

## Build (for the build submission)

**Demo video:** <!-- link -->

<!-- Photos of the finished Juicebox -->
