# node-hackathon

Hand-tracked live music. Current state: a single-page latency demo.

## Demo (`index.html`)

- A soft colour orb on a white screen; your hands show up as a 3D relief pushing through it.
- A soft string pad plays a chord progression in D major, a new chord every bar (3 s). Each next chord is picked
  by a small algorithm: which chords naturally follow the current one, how close each is to where the playing
  hands point (left = calm, at home; right = darker, borrowed chords), and how smoothly the voices move.
- Pinch thumb + index to play a note on top. Each hand is its own voice (Sound: Strings = violin right, cello
  left; Flute; Harp; Celesta), the left hand lower. Notes snap to the current chord, so they always fit; a held
  note moves to the nearest fitting note when the chord changes. With nobody playing, the harmony drifts home.
- Controls per hand: height = pitch, left/right = harmony (and pan), finger openness = brightness,
  distance to camera = dry vs. spacious, tilt = vibrato and an octave shimmer.
- All sound is synthesized in the browser (Web Audio), no samples.
- Tap the screen to play directly, as a touch-latency baseline.
- The top-left readout shows camera fps, inference time, frame age and audio output latency.

### Phone as camera, separate screen

Open the same page on two devices with the same room code:

- Phone: `?role=cam&room=node` — runs the camera and hand tracking, sends the hand landmarks.
- Screen: `?role=view&room=node` — draws the visuals and plays the sound. Any number of screens can join.
  It starts by itself; if the browser blocks sound, one key press or click on that device unlocks it.
  The phone picks the chords and sends each one to the screens, so every screen plays the same harmony.

The devices talk directly over WebRTC (PeerJS), using PeerJS's public server only to find each other, so
there is no backend to deploy. `&peer=host:port` points both at a self-hosted PeerJS server instead.
Without a `role` the page offers all three modes, including everything on one device (`?role=solo`).

It is one static file (MediaPipe hand tracking + Web Audio + a WebGL shader). The camera needs HTTPS or
`localhost`, so serve it from any HTTPS static host, or locally with `python3 -m http.server`.
