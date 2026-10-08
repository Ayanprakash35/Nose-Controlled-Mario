# Nose-Controlled Mario

Play Super Mario with your face. Your webcam tracks your nose in real time, and moving your head steers Mario: lean left or right to walk, lift your head to jump.

**[Live demo →](https://ayanprakash35.github.io/Nose-Controlled-Mario/)**

## Features

- Real-time nose tracking with **PoseNet** (via ml5.js)
- Full side-scrolling level built with p5.play: coins, enemies, lives and game over
- Classic Mario sound effects for jumps, coins, kicks and deaths

## How to play

1. Allow camera access and sit about an arm's length from the screen.
2. Press **Play Game** to start the level.
3. Move your nose to the **left** or **right** of the frame to walk.
4. Raise your head (nose toward the top of the frame) to **jump**.

## Built with

[p5.js](https://p5js.org/), [p5.play](https://molleindustria.github.io/p5.play/), [ml5.js](https://ml5js.org/) PoseNet

## Run it locally

The webcam needs a page served over `http://localhost` (not opened as a file):

```bash
git clone https://github.com/Ayanprakash35/Nose-Controlled-Mario.git
cd Nose-Controlled-Mario
python3 -m http.server 8000
```

Then open <http://localhost:8000> and allow camera access.

Everything runs in the browser. No video leaves your machine.
