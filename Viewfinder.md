# Viewfinder

The viewfinder is on the home page and, with a choice of scene and assignments, at [`/exposure/`](https://framevision.dawidolko.pl/exposure/). The rules are in [`js/lib/exposure.js`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/js/lib/exposure.js), the scenes in [`js/lib/scenes.js`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/js/lib/scenes.js) and the drawing in [`js/lens.js`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/js/lens.js).

## Settings

| Setting | Values |
| --- | --- |
| Aperture | f/1.4, 2, 2.8, 4, 5.6, 8, 11, 16 |
| Shutter | 1/1000 s to 1 s, eleven steps |
| ISO | 100 to 12800, eight steps |
| Focus | 15 points in five columns and three rows, or a click anywhere in the picture |
| Tripod | on or off |

Every step is one stop. The code counts with exact stops and shows the names used on cameras: f/5.6 is 5.657 and 1/125 is 1/128.

In the automatic mode, which is on at the start, the camera picks the shutter speed that brings the meter closest to zero. In the manual mode you set it yourself.

## Exposure

```text
camera EV = log2(aperture² / shutter time) − log2(ISO / 100)
meter     = EV of the scene − camera EV
```

A meter above zero means a picture that is too bright, one below zero too dark. Within 0.35 of a stop the viewfinder says "Correct exposure".

Example: the studio scene has EV 8. At f/2, 1/250 s and ISO 400 the camera EV is 10 − 2 = 8, so the meter shows 0.

## Depth of field and blur

The size of the blur disc on the sensor, for a point at distance `d` when the lens with focal length `f` and aperture `N` is focused at `s`:

```text
c = f² · |d − s| / (N · d · (s − f))
```

The result is divided by 36 mm, the width of the sensor, and so becomes a share of the width of the picture. The depth of field shown under the picture uses a circle of confusion of 0.03 mm and the hyperfocal distance `f² / (N · 0.03 mm) + f`.

Example: in the studio the sitter is at 1.8 m and the wall at 6.5 m. With 85 mm at f/2 focused on the sitter, the wall gets discs of about 4% of the picture width, and the sharp zone is about 5 cm deep.

## Camera shake

The limit is one divided by the focal length: 1/85 s for the studio scene, 1/35 s for the barber shop. Up to the limit the picture is sharp. Past it the blur grows with the time, to at most 5% of the picture width. On a tripod there is no shake.

## Scenes

| Scene | Lens | Light | Starts at |
| --- | --- | --- | --- |
| Studio portrait | 85 mm | EV 8 | f/2, 1/250 s, ISO 400 |
| Barber shop at night | 35 mm | EV 5 | f/2.8, 1/60 s, ISO 1600 |

On the exposure page the first scene starts at f/5.6. Each scene is one photograph with a description of its room: a box seen in perspective, with a vanishing point and the positions of the walls. From that the code knows how far every point is. The studio has a second layer for the sitter, so the wall behind can blur without touching the edge of the person.

## Drawing

One WebGL 2 shader draws the picture. For each pixel it takes 72 samples from a disc with the shape of a seven-blade aperture, then adds shake, brightness and grain. Grain grows with the square root of ISO. The picture is drawn only when a setting changes.

Without WebGL 2 the still photograph stays and only its brightness changes. With reduced motion switched on in the system, changes come without animation.

## Roll

The shutter button puts the picture on the roll. The roll holds the last eight, with small thumbnails, in `localStorage`. From there you can load the settings of a picture again or save it as a JPEG named after its settings. A saved picture has 1500 × 1000 pixels, or 330 × 220 when the browser has no WebGL 2.

## Assignments

| Task | Scene | Passes when |
| --- | --- | --- |
| Melt the background | Studio | Sitter in focus, f/2 or wider, within half a stop |
| Keep the whole barber shop sharp | Barber shop | f/8 or smaller, no shake, within half a stop |
| Low light without grain | Barber shop | ISO 400 or lower, no shake, within half a stop |
| A bright, airy portrait | Studio | Sitter in focus, no shake, meter from +0.7 to +1.3 |

![Exposure simulator in the dark theme](https://raw.githubusercontent.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/main/docs/readme/simulator.webp)

## Add a scene

1. Put the photographs in `img/photos/`.
2. Describe the scene in [`js/lib/scenes.js`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/js/lib/scenes.js): lens, light, starting settings, focus distance and the box of the room.
3. Add its choice and alternative text to [`src/finder.mjs`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/src/finder.mjs).
4. Set its still photograph in `setScene` in [`js/finder.js`](https://github.com/dawidolko/FrameVision-Project-HTML-CSS-JS-SASS/blob/main/js/finder.js), which names the two scenes.
5. Run `npm run build` and `npm test`.
