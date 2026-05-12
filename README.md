# Summit Rush

Summit Rush is a polished browser-based 2D hill climb racing game inspired by classic hill climb driving games. It is built as a single-file HTML5 Canvas game using only HTML, CSS, and vanilla JavaScript.

## Features

- Physics-based hill climb driving
- Procedural infinite terrain with hills, valleys, slopes, and steep sections
- Smooth side-scrolling camera with dynamic zoom
- Fuel, coin, distance, speed, and high-score systems
- Garage upgrades:
  - Engine power
  - Fuel capacity
  - Suspension
  - Tire grip
- Vehicle selection:
  - Hill Buggy
  - Formula 1
- Car color selection
- Stage-by-stage finish lines with rewards
- Clean landing and perfect landing bonuses
- Airtime, frontflip, and backflip bonuses
- Touch controls for mobile
- Keyboard controls for desktop
- Particle effects, clouds, mountains, dust, exhaust, and landing effects
- Generated sound effects using the Web Audio API
- Persistent progress using `localStorage`

## Controls

Desktop:

- `D` or `Right Arrow` - accelerate
- `A` or `Left Arrow` - brake / reverse / straighten vehicle
- `P` or `Esc` - pause

Mobile:

- Left button - brake
- Right button - gas

## How To Play

Drive as far as possible without running out of fuel or crashing. Collect coins and fuel cans along the terrain. Use coins in the Garage to upgrade the vehicle or switch between available vehicles.

Holding gas for longer builds extra speed, so the vehicle becomes faster over time. Brake also helps stabilize and straighten the vehicle, especially after jumps or on steep slopes.

## Garage

Open the Garage with the `Shop` button. From there you can:

- Choose a vehicle
- Change car color
- Buy upgrades using coins

All garage progress is saved locally in the browser.

## Run Locally

Open `index.html` directly in a browser, or run a small local server:

```bash
cd /Users/ogabek/Documents/codex-projects/climb-hill-codex
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Share On Same Wi-Fi

Start the local server:

```bash
python3 -m http.server 8000
```

Find your local IP address on macOS:

```bash
ipconfig getifaddr en0
```

If your IP is `192.168.1.25`, other users on the same Wi-Fi can open:

```text
http://192.168.1.25:8000
```

Keep the terminal running while others are playing.

## Project Structure

```text
.
├── index.html
└── README.md
```

Everything needed to run the game is inside `index.html`.
