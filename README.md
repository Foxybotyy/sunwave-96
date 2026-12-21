# Sunwave ’96

**[Play Sunwave ’96 in your browser](https://foxybotyy.github.io/sunwave-96/)**

![The Laguna bar across the sunlit lap pool in Sunwave ’96](./sunwave.jpg)

The park is empty and the slides are still running. Walk down the shallow steps, swim past the island or climb the tower for a ride. Take a waterproof camera from the café terrace and bring back a picture.

## Your first swim

Click or tap inside the scene to start sound. Drag to look around. Move forward while looking down to dive, then turn over and look up at the glass roof. The pool is open for free exploration. Timing a lap is optional.

| Control | Action |
| --- | --- |
| WASD or arrow keys | Move |
| Drag | Look around |
| Shift | Move faster |
| Space or Rise | Swim toward the surface |
| E or the action button | Use the nearest object |
| M or Map | Visit a location |
| H | Hide or show controls |
| K | Save a screenshot |
| Esc | Close the map, reveal hidden controls or return to the shallow steps |

On a touchscreen, hold a direction button with one thumb and drag the scene with the other. A current browser with WebGL 2 and hardware acceleration works best.

## Try these stops

- **Ball toss** — Bat a beach ball, watch it land and swim through the wake.
- **Slide stairs** — Follow the flights up to Lemon Drop, Coral Run or Aqua Loop. Press E at the launch point.
- **Return jets** — Start the jets underwater and swim into the current.
- **Time a lap** — Swim past the near flags, turn at the far end and return in the same lane for a 55 m time and split.
- **Last summer** — Pick up the waterproof camera. Press E to save a date-stamped JPEG to your device and F to put it away.
- **Citrus press** and **Cash drawer** — Mix a drink at Laguna or ring up a sale at the diner.

## How it works

This is the playable web build of a 1990s indoor water park. A custom simulation and rendering layer runs over Three.js and WebGL 2. Two overlapping wave grids let a wake near the swimmer coexist with the slower movement of an entire basin. The optical shader traces the pool lining, steps and walls, and accounts for total internal reflection underwater. The floating toys sample the changing surface and push energy back into it when they move.

Each slide has a curved centreline. Its slope, water flow and drag determine speed. At the outlet the path gives way to free flight, then a plunge and buoyant recovery. Precomputed indirect light, real-time sun shadows, locally captured reflections and moving caustics give the building different responses to the same light.

Eleven new effects were generated with ElevenLabs Sound Effects v3 through fal. Web Audio plays the edited recordings with distance, panning, room reflections and underwater filtering. Pictures saved with the camera stay on your device.

## Run the web build locally

Serve the repository root with a static HTTP server, for example `python -m http.server 8080 --bind 127.0.0.1`, and open [the local player](http://127.0.0.1:8080/). Keep the assets directory beside the HTML and JavaScript files. The published files include the finished player, its textures, baked lighting and audio. No build process or API key is required.

[Third-party credits and notices](./NOTICES.txt)
