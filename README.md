<div align="center">

# Living World

**An endless world made only of dots of light.**

Dawn, day, dusk and night. A storm, a fire, the stars, a black hole, and rebirth.

![A whale leaping from a moonlit sea, drawn entirely in dots](media/whale.webp)

[**Watch the full tour**](media/living-world-tour.mp4) (MP4, about one minute, no sound)

![HTML](https://img.shields.io/badge/HTML-single%20file-e34f26)
![JavaScript](https://img.shields.io/badge/JavaScript-no%20libraries-f7df1e)
![WebGL2](https://img.shields.io/badge/WebGL2-GPU%20points-990000)

</div>

> [!WARNING]
> **Flashing lights and fast motion.** This project includes lightning flashes, rapid streaks of light, spinning and camera movement. If you are sensitive to flashing lights or motion, please take care.

## About the project

Living World is an interactive piece of digital art that runs in the browser. One simple element, a dot of light, builds everything you see: water, clouds, fire, a whale, the stars and a black hole.

**Its purpose** is to give you a calm, immersive place to watch and to play with: one journey through nature and the universe that ends where it began. It also shows how much can be made with code alone, without image files, 3D models, sound files or libraries.

## The journey

One full cycle takes about three and a half minutes, then starts again.

| Dawn | Day | Dusk |
|:---:|:---:|:---:|
| ![Dawn](media/dawn.jpg) | ![Day with seabirds](media/day.jpg) | ![Dusk](media/dusk.jpg) |
| **Night** | **Storm** | **Fire** |
| ![Night with a whale and a lighthouse](media/night.jpg) | ![Storm](media/storm.jpg) | ![Fire on the sea](media/fire.jpg) |
| **Stars** | **Black hole** | **Rebirth** |
| ![Stars](media/stars.jpg) | ![Black hole](media/blackhole.jpg) | ![Rebirth](media/rebirth.jpg) |

## In motion

### Storm and fire

| Rain, heavy waves and lightning | The sea turns to flame |
|:---:|:---:|
| ![Storm animation](media/storm.webp) | ![Fire animation](media/fire.webp) |

### Falling into the black hole

The sea pours into the hole, you circle closer, and light stretches into spinning strands.

| The pull | The spiral |
|:---:|:---:|
| ![The sea pouring into the black hole](media/hole.webp) | ![Spiralling into the black hole](media/spiral.webp) |

![Spiral of light around the black hole](media/spiral.jpg)

### Light speed and rebirth

![Streaks of light at light speed](media/light.webp)

## What it can do

- **A living sea and sky** with rolling waves, clouds, a sun and moon, and colours that change with the hour.
- **Visitors:** seabirds, a leaping whale, falling stars and a lighthouse.
- **Weather and elements:** wind, rain, lightning and fire.
- **A black hole** with bent light, memories inside it, a spiral fall, a light-speed tunnel and a new dawn.
- **Sound made live** in the browser from noise and tones, with a volume control. It is silent until you switch it on.
- **A camera that rides the water**, gently when calm and roughly in a storm.
- **Adapts to the screen:** computers and phones, fewer dots on slower devices, and less motion if your system asks for it.

## Controls

![The timeline and controls](media/controls.jpg)

| Action | What happens |
|---|---|
| Play / pause button | Stops or resumes the journey |
| Drag the timeline | Moves through time |
| Click a moment's name | Travels to that moment |
| Speaker button and slider | Sound on, and volume |
| Touch the sea | Sends ripples across the water |
| Hold on the sea | Raises a swell |
| Drag across the sky | Blows the wind |
| Hold the sky | Brews a storm, or opens a black hole among the stars |

## On a phone

<p align="center"><img src="media/phone.jpg" alt="Living World on a phone screen" width="300"></p>

## Run it

1. Download or clone this repository.
2. Open `index.html` in a modern browser with WebGL2.

```bash
git clone https://github.com/temurbek2310/living-world.git
```

There is nothing to install or build, and it works offline.

## How it is made

| Part | Technology |
|---|---|
| Graphics | WebGL2 point sprites, with custom shaders |
| Logic | Plain JavaScript |
| Sound | Web Audio API |
| Layout | HTML and CSS, all inside `index.html` |

## Licence

The code is available under the [MIT License](LICENSE).

---

<sub>The previews were recorded from the project itself, frame by frame.</sub>
