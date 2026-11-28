<div align="center">

<img src="icon-512.png" width="168" alt="The ziti: a golden 3D noodle with red sauce dripping down its sides" />

# ZitiCam Pocket

**Your real eyes and mouth, living on a noodle. Right on your phone.**

Record the live-face ziti on a key color, then drop it over anything.

### [Open ZitiCam Pocket](https://bkd-ziti.github.io/ziticam-pocket/)

![version 0.3.3](https://img.shields.io/badge/version-0.3.3-e8b45a?style=flat-square)
![runs in Safari on iPhone](https://img.shields.io/badge/runs_in-Safari_on_iPhone-c8432b?style=flat-square)
![camera feed never leaves the phone](https://img.shields.io/badge/camera_feed-never_leaves_the_phone-7fbf6a?style=flat-square)

</div>

---

## why a noodle

People don't remember a face cam. They remember a feeling, a character, a voice they can follow. The ziti is a face that's honest without being exposed: your actual eyes, your actual mouth, your actual timing, set into a piece of pasta that turns its head when you do.

ZitiCam started as a stream overlay on the PC. **ZitiCam Pocket** is the same noodle, same look, same tuning, running entirely in your phone's browser. Nothing to install, no account, no upload.

## the ziti on its plate

The ziti pops up out of a plate of ziti: a low bed of pasta tossed in sauce, with basil and parmesan, on a glazed plate with a gold rim. Your real eyes and mouth sit up near the sauce at the top; below them the body carries on down into the pasta.

It's rigged like a face-tracked puppet: the head is pinned to your face, and everything below it follows less of it the further down it is.

| | how much it follows your head |
| --- | --- |
| **head** | all of it, instantly: where your head is, which way it faces, how it tilts |
| **body** | about half the turn and tilt, a beat late, and it leans over to reach the head: face left and the noodle turns left, lean and it leans |
| **plate** | the least: it slides and turns a little toward you, slowest of all |

| you | the ziti |
| --- | --- |
| move your head side to side | the body leans from the plate to keep under the head, and settles |
| sit up / slouch | it slides up out of the pasta / sinks back in, so it never stretches |
| lean in | it bends toward the camera |
| turn or tilt your head | the head turns with you; the body turns and tilts part of the way |
| talk | the head squashes with your jaw and the noodle gives a small hop |

The body is a smooth spine from the plate to the head, so it bows in one curve instead of creasing, and it trails behind without bouncing back.

The head never lags. **Look → Body follow** sets how much of the head's turn and tilt the body takes, **Look → Body lag** how far behind it trails. The plate is built in code when the app opens, so there's nothing extra to download and it works offline.

The **Plate** button on the main screen switches between the noodle on its plate and the classic floating noodle. Classic is the lighter of the two, handy on an older phone; each device remembers its own choice.

## how it works

```mermaid
flowchart LR
  cam["front camera"] --> track["face tracker<br/>MediaPipe"]
  track --> ziti["the ziti<br/>three.js"]
  cam -. "your eyes + mouth" .-> ziti
  ziti --> rec["recorder<br/>MP4 + your voice"]
  rec --> out["Photos, CapCut,<br/>anywhere"]
  classDef warm fill:#2a2119,stroke:#e8b45a,color:#f3e6cf
  class cam,track,ziti,rec,out warm
```

Every frame, the tracker finds your face, the noodle copies your head turn, and your eyes and mouth get cut from that exact frame and wrapped onto the pasta. Talk and the noodle squashes with your jaw and bobs on its plate.

## make a clip

1. Open the link in **Safari** on your iPhone. Tap **Start camera** and allow camera + mic.
2. Hold the phone the way you'll record, look at it, tap **Set straight**.
3. Tap the big red button. 3, 2, 1, you're rolling.
4. Tap again to stop. Watch it back, then **Save / Share** → **Save Video** puts it in Photos.

> Tip: in Safari tap **Share** → **Add to Home Screen** and it opens like an app.

## drop it over anything

Clips record on a flat **blue** background. Not green on purpose: the basil on the noodle is green, and a green key would eat it.

In CapCut: add the clip as an overlay, open **Chroma key**, pick the blue, then raise the intensity until the edges are clean. The noodle is rendered on a perfectly flat color, so it keys cleaner than any real green screen.

Need a different key? Tap the color chip: **Blue → Green → Pink**.

## controls

| button | what it does |
| --- | --- |
| **Blue / Green / Pink** | key color behind the noodle |
| **Sauce** | red-sauce outfit on or off |
| **Plate** | the noodle on its plate, or the classic floating noodle (lighter) |
| **Set straight** | makes your current head pose "looking ahead" |
| **Look** | eye and mouth size + placement, head follow, drift, talk bounce, calm, body follow, wobble, frame size + height, plate, eyebrows, flip, mirror, countdown, 720p / 1080p / 4K, 30 / 60 fps, mic clean / voice |
| **Stats** | frame rate against its budget, tracker speed, camera, mic level and recorder info |
| **Last take** | reopens your most recent take, including one kept from a session that closed or crashed |

Settings save on the phone. **Reset to stream look** brings back the stream PC's ZitiCam tuning.

## under the hood

- **Face tracking:** Google MediaPipe Face Landmarker 0.10.35, the same build as the stream PC, running in a background worker so a slow face check never holds up a video frame. 478 face points plus a jaw-open score; each answer comes back with the exact camera frame it measured, so the eyes and mouth never slide around. Served from this site, so it works offline after the first visit.
- **The noodle:** three.js r169 rendering `ziti.glb`, sauce and basil included. Only the noodle and its plate are anti-aliased: they're drawn sharp into their own image, sized to the box they fill on screen, then placed on the flat key color. On the plate the noodle is a skinned mesh on a nine-joint spine, shaped from the same model in code: the head joint is set straight from the face tracker, the body's base takes a share of the head's turn and tilt and leans toward it, eased so it trails without overshooting, and the joints between lie on a smooth curve with the bend gathered near the top.
- **The plate:** built at load in `ziti-plate.js`. Small ziti are dropped onto the plate one at a time and come to rest on whatever's already there, so they settle like real pasta; the ones buried under the sauce aren't drawn. The sauce is poured over that exact layer, then basil, tomato, herbs and parmesan. The pasta's shadows are worked out once from the same height map and baked into its colors, and the noodle's own shadow on the plate is a soft capsule worked out per pixel, so there's no shadow map to redraw every frame. The plate is solid, so it keys as cleanly as the noodle.
- **Staying smooth:** if the phone can't hold the frame rate, the noodle is redrawn every other frame at 60 fps, then drawn a touch softer. At 30 fps it's always redrawn every frame; only its sharpness gives way. Each step is measured and undone if it didn't help, and steps back up when there's headroom. On a phone at 4K the noodle and its plate are drawn at most 1920 pixels tall and scaled up to fill their box, which keeps 4K at 30 fps within reach of most phones.
- **Performance check:** open the app with `?bench=1` (or `?bench=60`), tap **Start camera**, and keep it in front for about a minute. It runs the noodle at 720p, 1080p and 4K with a moving, talking head and shows, for each size, whether it holds the frame rate, the lowest second, and how far the smoothness steps had to go.
- **Recording:** every drawn frame goes straight to the phone's hardware H.264 encoder with an exact timestamp ([Mediabunny](https://mediabunny.dev) writes the MP4), so takes are a true constant 30 or 60 fps. Up to 2160 × 3840 (4K). Older iPhones without that encoder fall back to Safari's built-in recorder, fed one frame per drawn frame.
- **Takes on disk:** takes are written to the site's private storage as they record, so long 4K takes don't have to fit in memory, and a take cut short by a crash is kept.
- **Clean audio:** the mic opens only while you record, with the iPhone's call-style processing switched off, so takes capture your voice as it is. It's recorded on the audio thread through one steady line, so drawing can never cause gaps, and a level meter in the timer shows sound is really arriving. Flip **Look → Mic → Voice** if you're somewhere loud.
- **Privacy:** your camera feed, your face and your takes stay on the phone. This site only hands your browser the files below.

## files

| file | what it is |
| --- | --- |
| `index.html` | the screen: camera view, buttons, sheets |
| `app.js` | tracking, the noodle, recording, controls |
| `ziti-rig.js` | the head, neck and body, and how they move (identical in Nippon) |
| `ziti-plate.js` | the plate of ziti the noodle pops out of (identical in Nippon) |
| `perf-check.js` | the `?bench=1` performance check (identical in Nippon) |
| `tracker-worker.js` | the face tracker, off the main thread |
| `recorder-wc.js` | constant-frame-rate recorder (WebCodecs + Mediabunny) |
| `audio-tap.js` | collects the mic on the audio thread for the recorder |
| `take-writer.js` | writes takes to the site's private storage as they record |
| `sw.js` | offline support |
| `vendor/` | MediaPipe tasks-vision 0.10.35 and Mediabunny 1.65.2, unmodified |
| `ziti.glb` | the 3D ziti (v2, sauce + basil) |
| `face_landmarker.task` | MediaPipe face model |
| `three.module.min.js`, `GLTFLoader.js`, `RoomEnvironment.js`, `BufferGeometryUtils.js` | three.js r169 |
| `manifest.webmanifest`, `icon-180.png`, `icon-512.png` | home-screen app setup |

<details>
<summary><b>URL flags for testing</b></summary>

| flag | effect |
| --- | --- |
| `?debug=1` | stats on from the start |
| `?bench=1` / `?bench=60` | the performance check: every recording size at 30 (or 60) fps, with a pass or fail for each |
| `?autostart=1` | skip the start screen |
| `?notrack=1` | run without the face tracker |
| `?mime=video/mp4` | force a recorder format |
| `?mp=<url>` | load MediaPipe from another location |
| `?track=page` | run the face tracker on the page instead of a worker |
| `?rec=mr` | use the browser's built-in recorder |
| `?memrec=1` | keep takes in memory instead of storage |

</details>

## what's next

- [x] **v0.1:** record on a key color, save to Photos
- [x] **v0.1.1:** cleaner, more consistent audio
- [x] **v0.2:** 4K and 60 fps, steady constant-frame-rate takes, saved to storage as you record, works offline after the first visit
- [x] **v0.3:** the ziti gets a head, neck and body, and pops up out of a plate of ziti that moves with you
- [x] **v0.3.1:** the plate at half the cost, a Plate button on the main screen, and a built-in performance check
- [x] **v0.3.2:** a smooth spine with no neck crease; the body follows about half of the head and the plate the least, trailing without bouncing
- [x] **v0.3.3:** a shorter body: the plate sits closer under the head
- [ ] react mode: a clip from your camera roll plays behind the noodle while you record
- [ ] teleprompter only you can see, never in the video
- [ ] native iPhone app: film with the back camera while the noodle reacts in the corner

## credits

- [three.js](https://threejs.org), MIT license (see `licenses/three.js-LICENSE.txt`). That license covers three.js only.
- [MediaPipe](https://ai.google.dev/edge/mediapipe), Apache 2.0 (see `licenses/mediapipe-NOTICE.txt`)
- [Mediabunny](https://mediabunny.dev), MPL-2.0 (see `licenses/mediabunny-LICENSE.txt`)
- The ziti, its sauce and its basil: © BKDziti LLC

<div align="center">
<br>
<sub>a <b>BKDziti</b> experiment · rethinking food, media, and interaction, online and in person</sub>
</div>
