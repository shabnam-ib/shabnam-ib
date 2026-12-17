<img src="assets/header.gif" width="100%" alt="Shabnam Ibrahimli · Artificial Intelligence and Computer Science · AI engineering and robotics">

<p align="center">
  <strong>University of Birmingham</strong> &nbsp; · &nbsp; BSc Artificial Intelligence and Computer Science
</p>

I’m Shabnam, a second-year student working towards a career in AI engineering. I like figuring out why a result looks wrong. So far, that’s meant tracking down an unstable sensor reading on a robot and working out how the darts player with the best average aim lost by 84 points.

## Selected projects

### [Darts player performance analysis](https://github.com/shabnam-ib/Player_performance_analysis)

<a href="https://github.com/shabnam-ib/Player_performance_analysis"><img src="assets/darts.png" width="100%" alt="50 throws per player. Player 1 scored 331, Player 2 scored 415 and Player 3 scored 107."></a>

Player 1’s average landing point was closest to the bullseye. But throws on opposite sides of the board cancelled each other out in the average. **Player 2 won** by landing 33 of 50 throws in the centre ring.

I wrote the scoring logic, menu and charts for a university assignment. The plots above show all 150 throws on the same scale.

`Python` · `pandas` · `Matplotlib` &nbsp; [Explore the results](https://github.com/shabnam-ib/Player_performance_analysis#results)

### [Bluetooth-controlled walking robot](https://github.com/shabnam-ib/STM32-Bluetooth-Robot)

<a href="https://github.com/shabnam-ib/STM32-Bluetooth-Robot"><img src="assets/ble.png" width="100%" alt="A phone running LightBlue sends a command over Bluetooth Low Energy to the STM32 firmware."></a>

During my robotics internship at **Mocyborg in Shanghai**, I tested how a walking robot responded to commands from a phone. I built the firmware in Keil µVision, flashed it with ST-LINK and used LightBlue to check whether the robot moved in the direction I requested.

`STM32` · `Keil µVision` · `ST-LINK` · `Bluetooth LE`

[19-second demo](https://github.com/shabnam-ib/STM32-Bluetooth-Robot/blob/main/Mocyborg-Demo.mp4) · [Download the full test with audio (2 min 12 s)](https://github.com/shabnam-ib/STM32-Bluetooth-Robot/releases/download/v1.0/Movie.on.07.08.26.at.13.41.mov)

### [Arduino mobile robot](https://github.com/shabnam-ib/Arduino-Mobile-Robot)

<a href="https://github.com/shabnam-ib/Arduino-Mobile-Robot"><img src="assets/robot.png" width="100%" alt="Three steering examples. The robot drives forward on a clear path, reverses and turns right for a left obstacle, and reverses and pivots right when both sensors detect obstacles."></a>

I led a **six-person team** over ten weeks. I wrote the code that displayed readings from both infrared sensors and programmed the robot’s response to its touch-sensitive whiskers.

When the readings fluctuated, we checked the circuit and found that the resistors had the wrong value. Fitting the specified 2 kΩ resistors stabilised the readings.

`Arduino` · `C++` · `Infrared sensors` · `Servo control`

[Robot demo](https://github.com/shabnam-ib/Arduino-Mobile-Robot/raw/refs/heads/main/videos/robot-demo.mp4) · [Team presentation](https://github.com/shabnam-ib/Arduino-Mobile-Robot/raw/refs/heads/main/videos/team-presentation.mp4)

## What I work with

| Area | Tools | What I use them for |
| --- | --- | --- |
| Data analysis | Python, pandas, Matplotlib | Scoring throws and comparing distributions |
| Embedded systems | Arduino, Keil µVision, ST-LINK | Building firmware and debugging sensor readings |
| Robot testing | LightBlue, Bluetooth LE | Checking how commands translate into movement |

**Next up** · I’m learning how to evaluate machine learning models in Python. My next goal is to compare a model with a simple baseline and explain where its predictions go wrong.
