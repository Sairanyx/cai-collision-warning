<p align="center"><img src="pictures/banner.svg" alt="CAI, Collision Awareness Indicator. CAI can see it before it happens." width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/Award-Best%20Idea%20%2F%20Technical%20Product-FAD60A?labelColor=0E1B2B" alt="Award: Best Idea %2F Technical Product">
  <img src="https://img.shields.io/badge/Hardware-ESP32--S3%20%7C%20LiDAR-FAD60A?labelColor=0E1B2B" alt="Hardware: ESP32--S3 %7C LiDAR">
  <img src="https://img.shields.io/badge/Vision-YOLOv8%20%7C%20ByteTrack-FAD60A?labelColor=0E1B2B" alt="Vision: YOLOv8 %7C ByteTrack">
  <img src="https://img.shields.io/badge/Simulator-Pygame%20%7C%20Gymnasium-FAD60A?labelColor=0E1B2B" alt="Simulator: Pygame %7C Gymnasium">
</p>

**CAI is a roadside warning device. It spots a cyclist or scooter heading for a collision with a turning car and lights up the crossing before it happens.**

A driver turning right often misses a cyclist coming up beside them. Both can have a green light. This is called a right hook, and it is the situation CAI was designed for.

> **A student demo project.** Four of us built CAI in spring 2026 for the *Startup!* course of Turku University of Applied Sciences and the University of Turku. The goal was to learn how a startup works: find a real problem, talk to people, build a prototype and pitch it. It is not a product and must not be used for real road safety.
>
> CAI won the jury's award for **best idea / technical product** at the final pitch on 25 March 2026.

| The prototype | The browser simulator |
|---|---|
| <img src="pictures/demo.gif" alt="The prototype box is opened and its warning lights switch on" width="260"> | <img src="pictures/simulator.gif" alt="CAI detects a scooter, lights up the crossing and the car brakes" width="480"> |

## How it works

![Three steps from our pitch: detects with a camera feed, predicts collision risk, warns by lighting the crossing and making a sound](pictures/how_it_works.png)

That is the full concept from our pitch. We built its parts as four separate demos, which are not connected to each other:

| Part | What it does | Made with |
|---|---|---|
| [**LiDAR pole**](main) | Measures distance and speed, then switches on real warning lights | ESP32-S3, TF-Mini Plus, ESP-IDF, C |
| [**Camera detection**](camera) | Tracks people, bikes and motorcycles and predicts where they are going | Python, YOLOv8, ByteTrack, OpenCV |
| [**Pygame simulator**](simulator) | Replays the right hook, with you as the driver or with a trained agent | Pygame, Gymnasium, PPO |
| [**Landing page**](docs/index.html) | Presents the idea, with a simulator that runs in the browser | HTML, CSS, JavaScript |

There are also [3D concept models](concept) of the device on a traffic light pole, for [OpenSCAD](https://openscad.org/), and the [pitch presentation](https://prezi.com/view/KKK2Usd1erZSGRLbJ95g/) on Prezi.

## The Pygame simulator

A car and a cyclist approach the same crossing, both with a green light. You decide whether the car brakes.

![The car turns and hits the cyclist, then in a second run it brakes and the cyclist passes safely](pictures/pygame.gif)

```bash
cd simulator
pip install -r requirements.txt
python sim.py --car-speed 32 --bike-speed 34
```

| Key | Action |
|---|---|
| Space | Brake |
| Enter | Keep going |
| R | Restart |
| Q | Quit |

The same scenario is also a reinforcement learning environment. `python train_agent.py` trains an agent to decide when to brake, and `python train_agent.py --eval` shows what it learned. No trained model is included.

## How the LiDAR pole decides

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0E1B2B','primaryTextColor':'#FAD60A','primaryBorderColor':'#FAD60A','lineColor':'#C9A800','edgeLabelBackground':'#183055','tertiaryTextColor':'#F4F0E8'}}}%%
flowchart LR
  L["TF-Mini Plus<br/>LiDAR"] --> E["ESP32-S3<br/>10 checks a second"]
  E --> N["Within 50 cm"]
  E --> T["Collision in<br/>under 2 seconds"]
  N --> W["Warning on"]
  T --> W
  W --> F["Floodlight"]
  W --> S["Blinking LED strip"]
```

- **Time to collision:** distance divided by approach speed. Under 2 seconds is danger.
- **Very close:** anything within 50 cm also triggers it, for up to 3 seconds, so a parked object doesn't keep the light on.
- **Range:** it ignores everything beyond 6 m.
- **Bad readings:** jumps faster than 30 km/h are treated as sensor errors.
- **No flicker:** the warning stays on until 4 seconds after the danger has passed.

This is what it looks like over USB:

```
Distance: 55 cm
TTC DANGER! Dist: 49 cm, Speed: 39 cm/s
TTC DANGER! Dist: 130 cm, Speed: 156 cm/s
TTC DANGER! Dist: 107 cm, Speed: 224 cm/s
```

## Hardware

| Part | Job |
|---|---|
| ESP32-S3 board | Reads the sensor and makes the decision |
| TF-Mini Plus LiDAR | Measures the distance |
| 100 W COB LED with step-up driver, heatsink and fan | Floodlight, run at about 60% |
| 5 V LED strip | Blinking warning |
| Two 5 V relays | Switch the two lights |
| Four 21700 cells in series with a BMS | Power |
| USB-C step-down module | 5 V for the electronics |

| Signal | ESP32 pin |
|---|---|
| LiDAR UART TX / RX | GPIO 12 / 13 |
| Blinking LED strip relay | GPIO 5 |
| Floodlight relay | GPIO 6 |

<details>
<summary><b>Wiring diagram</b></summary>

![Hand-drawn wiring of the ESP32, LiDAR, relays, lights and battery](pictures/wiring_diagram.jpg)

</details>

<details>
<summary><b>More photos and the heat test</b></summary>

| ESP32-S3 | Floodlight | Power switch |
|---|---|---|
| ![ESP32-S3 on the breadboard](pictures/esp32.jpg) | ![LED set into the box](pictures/floodlight.jpg) | ![Power switch on the box](pictures/switch.jpg) |

The box is an old filament box. Cardboard is easy to cut and good enough for a demo.

Under continuous load the LED reached **126 °C**. That is fine for short demos at 60%, but a permanent version needs better cooling.

| | |
|---|---|
| ![Thermal image with a maximum of 81.9 °C](pictures/thermal_fan.jpg) | ![Thermal image with a maximum of 125.8 °C](pictures/thermal_led.jpg) |

</details>

## Run the other demos

### LiDAR pole

You need [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/get-started/). From the main folder:

```bash
idf.py set-target esp32s3
idf.py build
idf.py -p <PORT> flash monitor
```

The firmware is one file, [main/blink_example_main.c](main/blink_example_main.c). It started from Espressif's blink example, hence the name.

To see the distance as a live graph, close the monitor, set `COM_PORT` in [main/serial_plotter.py](main/serial_plotter.py), then:

```bash
pip install pyqtgraph pyserial pyqt5
python main/serial_plotter.py
```

### Camera detection

```bash
cd camera
pip install -r requirements.txt
python cai_collision_predictions.py
```

It uses your webcam and downloads the YOLO model on the first run. Press `q` to quit.

- [cai_collision_predictions.py](camera/cai_collision_predictions.py) predicts two seconds ahead and warns if the path enters the conflict zone within 1.5 seconds.
- [cai_detect_track_warn.py](camera/cai_detect_track_warn.py) is the simpler first version. It warns about anything fast inside the approach zone.

The zones are set by hand for a 1280×720 picture, so edit them at the top of each file to match your camera. Speeds are in pixels per second and use the computer's clock, so they are only right for live video.

### Landing page

Open [docs/index.html](docs/index.html) in a browser. Set the speeds, switch CAI on or off and press **Run scenario**.

## What we learned

- **Test the problem before the product.** We interviewed more than 20 cyclists, drivers and pedestrians. Two bus drivers brought up the right-hook blind spot without being asked.
- **The user is not always the customer.** Cyclists and drivers would benefit, but a city or an insurance company would pay.
- **Build on what exists.** An industry expert told us how slow and costly approval is, so the idea changed from a new pole to a device on existing traffic lights.
- **A rough demo beats a polished plan.** A cardboard box with real lights said more than slides could.

## Team

| | |
|---|---|
| **Eduard Rednic** | Camera detection, simulators, landing page, logo and pitch |
| **Jair Marttila** | Hardware, firmware and hardware documentation ([original repository](https://github.com/jamartinot/bicycle-collision-radar-pole)) |
| **Ruwan Fernando** | Research and interviews |
| **Aziz Ullah** | 3D and concept design, interviews |
