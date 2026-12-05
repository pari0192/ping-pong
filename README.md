# Ping Pong
It is a fast , interactive arcade ping pong game written in python using Pygame. The player controls the right paddle with arrow keys and competes against an computer controlled opponent paddle on the left.

## Description
Ping Pong is a desktop 2D arcade game built in python with Pygame. It features a 1280 X 720 arena , smooth frame rate independent movement , paddle and wall collision physics, a computer apponent that tracks the ball and persistent score saving in JSON format.

## Preview
- Starting Point
![Ping Pong Start Point](./screenshots/starting%20point.png)
- Gameplay
![Ping Pong Gameplay](./screenshots/gameplay.png)

## Getting Started
### Dependencies
- Python 3.8 or higher
- Pygame (`pygame`)
- Any OS with a display (Windows, macOS, Linux)

### Installing
1. Clone the repo
``` bash 
git clone https://github.com/pari0192/ping-pong.git
```
2. Navigate into the project folder:
```bash
cd ping-pong
```
3. Install Pygame:
```bash
pip install pygame
```


### Run the game from the root folder

## Features
- smooth delta time movement
- computer controlled opponent paddle that tracks the ball
- horizontal and vertical paddle & wall collision detection
- randomized ball launch direction after each point
- live scoreboard displayed in the arena
- auto score saving to `data/score.txt` on exit

## Folder Structure
```text
main.py
setting.py
sprite.py
data/
    score.txt
README.md
```
## How to run
```bash
python main.py
```
(or `python3 main.py` depending on your system) in the root terminal of the project.


## GamePlay
- The game opens in a **1280x720** window
- You control the **right paddle** using the **Up (`↑`)** and **Down (`↓`)** arrow keys
- The **left paddle** is controlled automatically by the AI opponent
- The ball launches from the center in a random diagonal direction
- Bounce the ball past the opponent's paddle to score a point; if it passes your paddle, the opponent scores
- Close the game window to quit and save the current score to `data/score.txt`

## Help
If you get a `command not found: python` or `No module named 'pygame'` error:
- Download Python from https://www.python.org/downloads/
- Install Pygame with:
```bash
pip install pygame
```


## Release
[![Release](https://img.shields.io/github/v/release/pari0192/ping-pong)](https://github.com/pari0192/ping-pong/releases/latest)


## License
MIT License © 2026 Pari. Free to use, modify and distribute.