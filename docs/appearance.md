# Appearance

How the plan looks and how people move around it: skins, colors, sizes, rotation, zoom and
styling.

Back to the [README](../README.md).

- [Skins](#skins), [named colors](#named-colors) and [room tints](#room-tints)
- [Overlay scale](#overlay-scale): the size of badges and labels
- [Compact header](#compact-header)
- [Rotation that follows the screen](#rotation-that-follows-the-screen)
- [View controls and line art](#live-appearance-and-view-controls) and [SVG export](#svg-export)
- [Moving between rooms](#moving-between-rooms) and
  [zoom buttons](#zoom-buttons-and-dragging)
- [Styling hooks](#styling-hooks-card-mod) for card-mod

## Skins

A skin restyles the whole plan. Pick one under **Project → Style → Plan style → Skin**, or set it
in YAML:

```yaml
type: custom:easy-floorplan-card
skin: tron
```

| Skin | What it looks like |
| --- | --- |
| `default` | Follows your Home Assistant theme. |
| `odnetnin` | Thick charcoal outlines on warm cream, rounded-square badges, red accent, yellow for anything on. |
| `pastel` | Soft and low-contrast: muted mauve walls on blush paper, peach for active devices. |
| `tron` | Neon on near-black: thin glowing cyan walls, amber for active devices. Light pools read best here. |

<img width="300" height="300" alt="Default skin" src="https://github.com/user-attachments/assets/ce2d6545-10f4-4aa2-bbd7-0dcae08c27f5" />
<img width="300" height="300" alt="Odnetnin skin" src="https://github.com/user-attachments/assets/1d46f7a3-b894-4fcb-bdb9-a55270b8e4e4" />
<img width="300" height="300" alt="Tron skin" src="https://github.com/user-attachments/assets/de5b0825-3bff-4817-8a26-8f887bab8c48" />

Colors you set yourself on a room, a device or the background win over the skin. A background
image still covers the skin's paper, and the editor's own controls keep your Home Assistant theme.

### Rolling your own

A skin is a set of CSS variables. Set them on `ha-card` with
[card-mod](#styling-hooks-card-mod) to make your own, or to change one part of a skin. Any
variable you leave out keeps its default.

```yaml
type: custom:easy-floorplan-card
card_mod:
  style: |
    ha-card {
      --fp-skin-bg: #101820;
      --fp-skin-wall: #f2aa4c;
      --fp-skin-text: #f2f2f2;
      --fp-skin-accent: #f2aa4c;
    }
```

- **Do not quote the values.** `--fp-skin-wall-width: 5` works; `"5"` draws hairline walls.
- **On top of a built-in skin, add `!important`**, or the skin wins:

  ```yaml
  type: custom:easy-floorplan-card
  skin: tron
  card_mod:
    style: |
      ha-card {
        --fp-skin-accent: #f2aa4c !important;
      }
  ```

- To style one skin only, use the `data-skin` attribute on the card element.

| Token | Default | Paints |
| --- | --- | --- |
| `--fp-skin-bg` | card background | The canvas paper. |
| `--fp-skin-card-bg` | card background | The card around the canvas. |
| `--fp-skin-wall` | theme text color | Walls, and the jambs and leaves of openings. |
| `--fp-skin-wall-width` | `8` | Wall stroke width. **Keep at 10 or below**, or doors do not fully clear the wall. |
| `--fp-skin-wall-filter` | `none` | A CSS `filter` on the walls, e.g. `drop-shadow(0 0 4px #22d3ee)`. |
| `--fp-skin-accent` | theme primary | Ripples, trackers, room fills, active doors, the floor switcher. |
| `--fp-skin-accent-ink` | theme text-on-primary | Reading color on the accent. Set it whenever your accent is pale. |
| `--fp-skin-active` | theme active color | Badge color for a device that is on. |
| `--fp-skin-active-ink` | theme text color | Icon/reading color on that badge. Set it whenever the active color is pale. |
| `--fp-skin-text` | theme text color | Labels, free text, room names, card title, editor grid. |
| `--fp-skin-badge-bg` | card background | Badge and label-chip background. |
| `--fp-skin-badge-border` | divider color | Badge border color. |
| `--fp-skin-badge-border-width` | `1.5px` | Badge border weight. |
| `--fp-skin-badge-radius` | `50%` | Badge roundness — `50%` a circle, `30%` a rounded square. |
| `--fp-skin-badge-shadow` | `0 1px 3px rgba(0,0,0,0.2)` | Badge shadow. |
| `--fp-skin-furniture` | `#9e9e9e` | Furniture with no color of its own. |
| `--fp-skin-glow` | `#ffd9a0` | Light-pool color for a bulb that reports none. |

## Named colors

Name a color once and use the name throughout the plan. Change the color, and everything using it
follows.

Add names under **Project → Style → Named colors**. Every color field then has a dropdown that
lists them. In YAML, a name becomes `var(--fp-color-<name>)`, in lowercase and with `-` for
anything that is not a letter or digit: `Warm white` is `var(--fp-color-warm-white)`.

```yaml
type: custom:easy-floorplan-card
palette:
  - name: Warm
    color: "#ff8800"
  - name: Alert
    color: "#e53935"
floors:
  - id: ground
    areas:
      - id: living
        color: var(--fp-color-warm)
    items:
      - id: thermostat
        entity: sensor.living_temperature
        stateColor:
          - above: 25
            color: var(--fp-color-alert)
          - above: 0
            color: var(--fp-color-warm)
```

- **Renaming** a color updates every reference to it.
- **Deleting** one writes its color into the fields that used it, so the plan looks the same.
- **Two names cannot share a reference.** The editor refuses a name that would clash.
- **Following your theme:** a named color can be a theme variable, such as
  `var(--primary-color)`.

## Room tints

**Project → Style → Plan style → Room tints** gives each room without a color of its own a soft
tint, different from the rooms it shares a wall with:

```yaml
type: custom:easy-floorplan-card
roomTints: auto
```

A room keeps its tint when the card reloads. Adding a room can change the tint of the rooms next to
it. A room's own `color`, an outdoor area's default color and a live `stateColor` or `activeColor`
all win over the tint. A tinted room has an opacity of `0.18` unless you set its `opacity`.

There are eight tints, each with a light and a dark version. To change one, set
`--fp-room-tint-1` to `--fp-room-tint-8` in a theme or with card-mod, or add a
[named color](#named-colors) called `Room tint 1` to `Room tint 8`.

| | Light | Dark |
| --- | --- | --- |
| 1 sage | `#5f9a68` | `#9fd8a8` |
| 2 sky | `#3f86c4` | `#8ec8f2` |
| 3 lilac | `#8c6cc0` | `#c8b0f2` |
| 4 sand | `#b48a48` | `#e6c790` |
| 5 teal | `#2f9a90` | `#7fdcd0` |
| 6 rose | `#bf6a8a` | `#f2aac4` |
| 7 slate | `#6a7c96` | `#b6c4da` |
| 8 olive | `#8c9640` | `#d0d884` |

## Top-hinged windows

*"My windows are hinged at the top and swing out at the bottom."*

Every other opening the card draws rotates **within** the plan: a casement
sweeps an arc across the floor, a slider travels along the wall. A top-hung
sash rotates about a horizontal axis and leaves the plan altogether — so in
plan you see it edge-on, a blade projecting from the wall and narrowing as it
goes, with the hinge knuckles left behind on the wall line and the glass it
vacated drawn as a broken line.

![A top-hinged window shut, part open, wide open, and opening inward](img/awning-window.png)

```yaml
openings:
  - id: bath
    type: window
    motion: awning
    'x': 300
    'y': 500
    length: 120
    angle: 0
    entity: binary_sensor.bathroom_window
```

Bind a position-aware `cover` and it projects proportionally, the way a partly
open casement swings partly.

### A motion, not a hinge direction

`awning` sits beside `swing`, `slide`, `roll` and `fixed` rather than being a
hinge setting on `swing`. Calling it a direction would have left two neighbours
meaningless without saying so: an awning has no hinge **jamb** to pick, so
`flipH` has nothing to mirror, and no second leaf to hang, so `sash` has nothing
to count. The editor offers neither, and the card ignores both.

`flipV` **does** still mean something — which side of the wall the sash swings
out to. Which is also how you draw a bottom-hinged **hopper** that tilts inward:
same picture, other side of the wall, so it needs no motion of its own.

Offered on windows only, for the same reason `fixed` is: a top-hung sash is a
window, and a top-hung door is not a thing. A hand-written config may still set
it on a door and the card draws it honestly — this is about what the editor
suggests, not what it allows.

## Roof windows

*A velux, a roof light, a lantern — a hole in the ceiling rather than in a wall.*

A skylight is drawn as the rectangle it is, seen from below, with four marks
each doing a job:

- **the kerb**, a plain rectangle in the wall's own colour, because that is what
  the hole is lined with and what makes it read as structure rather than as a rug;
- **dashed diagonals**, the floor-plan convention for anything above the cut
  plane. They are the only thing that tells a roof light from a rectangular
  piece of furniture at a glance;
- **the sash**, which foreshortens as it opens. A velux is hinged at its head
  and swings out, so from directly below you never see it sweep anywhere — you
  see it get shorter, until wide open it is the edge-on sliver beside its own
  hinge. It is the [top-hinged window](#top-hinged-windows) one axis further
  round, and it is the honest picture: a plan view of a top-hung sash has
  nowhere else to go;
- **the hinge line**, thicker, along the head edge, so a shut skylight still
  says which way it opens. Editor: **Hinged at**.

```yaml
openings:
  - id: velux
    type: skylight
    'x': 450
    'y': 220
    length: 100      # the long side
    width: 60        # the short one — a roof window is a rectangle
    angle: 0
    entity: cover.velux            # the sash
    shutterEntity: cover.velux_blind   # the blind, which is what darkens the room
```

Because it stands in no wall, a skylight snaps to none: click anywhere inside a
room to drop one, and it stays where you put it. Nothing cuts the wall band for
it, no lamp's pool passes through it, and it is never the way into a
[dead space](behavior.md#dead-spaces) — you cannot walk through a ceiling.

### The blind is the switch, not the sash

The thing about a velux that surprises people. It is glass, so `glazed` defaults
**on** and opening the sash changes nothing about the light: what darkens the
room under it is the blackout blind. Bind it to `shutterEntity` and the slats
are drawn across the glass, from the same edge the sash is hung at.

A skylight's blind is the one shutter in the plan you look at **face-on** — a
wall opening's is edge-on, so however far it has travelled the drawing can only
say up or down. Here half a blind is visibly half a blind, and the patch of sun
on the floor narrows to match it — and slides to the edge of the glass the blind
has not reached, which is where the light is actually coming through.

For the roof **hatch** — a loft door, a smoke vent, a lantern with a solid flap
— set `glazed: false` and the sash itself becomes what lets the light in.

See [Skylights](lighting.md#skylights) for where that light lands. In the
[3D view](#3d-view) the same skylight lies at the wall tops and tilts open from
its hinge, with the blind drawn flat beneath the glass.

## Passages

*An open doorway, an archway, the frame an internal door was taken out of.*

A `passage` is a gap in a wall with nothing in it. It is placed like a door —
it snaps onto the nearest wall and takes one number, its width — but the card
draws only the gap: no leaf, no swing arc, no jambs.

```yaml
openings:
  - id: dining_arch
    type: passage
    'x': 428
    'y': 1532
    length: 82
    angle: -90
```

It is always open. Lamps and the sun pass through its whole width, and it is a
way into a [dead space](behavior.md#dead-spaces) exactly as a door is. Nothing
can shut it: `invert` does not reach it, a bound `entity` only gives it a badge
and tap actions, and binding one never turns it back into a door, whatever the
entity's device class. A `shutterEntity` still hangs over the gap — a roller
grille across a serving hatch — and stops the light when it is down.

On the card there is nothing to press unless an entity is bound. In the editor
a dashed line marks the gap, so there is something to see and pick up. Pick
**Passage** from the toolbar, or turn an existing door into one with **Type**,
which drops the settings only a leaf had: leaves, sliding style, glazing and
`invert`. Turning a passage back into a door drops them too, so a hand-written
passage that carried them comes back as a plain door.

In the [3D view](#3d-view) the wall is cut for a passage as for a door, and
nothing stands in the gap but its shutter.

## Balcony railings

In **3D view**, railings stand at half the configured wall height and retain
their 40% thickness. They follow the wall colour and opacity, while continuing
to let light through. At zero wall height the normal flat railing is drawn.

*"Allow a wall in the floor plan to be marked as belonging to a balcony, rather than being
treated as a full-height wall."* (issue #182)

Every line the card draws used to be a wall, and walls stop light. A balcony drawn with
walls came out as a sealed box: its lamp stopped dead at the edge, and the railing stood
between the sun and the balcony door behind it, so no sunlight ever came in that way.

Set a wall's **Kind** to **Railing** and it is drawn thin, and light carries on over it —
a lamp's pool spills past the edge, and the sun reaches the door again.

The sun comes in over the whole length of a railing, so it lights the balcony floor and
not only the door behind it. A glazed or open door carries that same light on into the
room; it does not add a second patch of its own. A window or door in the railing adds
none either, as the railing already lets the light through there.

![Before and after: a lamp pool clipped at the balcony edge, then spilling over a thin railing with sunlight entering the balcony door](img/balcony-railing.png)

```yaml
walls:
  - { id: rail-west,  x1: 220, y1: 250, x2: 220, y2: 380, kind: railing }
  - { id: rail-south, x1: 220, y1: 380, x2: 540, y2: 380, kind: railing }
  - { id: rail-east,  x1: 540, y1: 380, x2: 540, y2: 250, kind: railing }
```

A railing also seals off no [dead space](behavior.md#dead-spaces): whatever it encloses is
open to the air. It still takes doors and windows the way a wall does — a gate in a
railing is a door — and an explicit **Thickness** is scaled down with it, so a railing
stays thinner than the walls beside it.

## Floor switcher

<a name="floor-button-appearance"></a><a name="where-the-floor-switcher-sits"></a>
See [Floor button appearance](floors-and-3d.md#floor-button-appearance) and
[Where the floor switcher sits](floors-and-3d.md#where-the-floor-switcher-sits).

## Overlay scale

`overlayScale` sets how badges, labels, room names and text are sized. In the editor it is
**Project → View → Size**.

| Mode | Sizes are in | Use it when |
| --- | --- | --- |
| `plan` (**Canvas units**) | Canvas units, so everything shrinks and grows with the drawing | Almost always. New plans use it |
| `fixed` (**Fixed pixels**) | Screen pixels, whatever the size of the card | The card is shown larger than its canvas, or on a wall tablet that is read from across the room |

A plan with no `overlayScale` uses `fixed`. The editor shows badges at the size the card will.

**Looks right on a computer but crowded on a phone?** That is `fixed`: the drawing shrinks and the
badges do not. Switch to **Canvas units**.

<a name="fixed-and-when-to-reach-for-it"></a><a name="where-it-helps-and-where-it-costs"></a>
**Text too small on a narrow card?** With `plan`, labels shrink along with the plan. On a canvas
980 units wide, at the default sizes:

| Card width | Room name | Device label |
| --- | --- | --- |
| 1200 | 17px | 15px |
| 800 | 11px | 10px |
| 600 | 9px | 7px |
| 450 | 6px | 6px |
| 350 | 5px | 4px |

Below about two-thirds of the canvas width, raise `labelSize` to 20 or 24, or set a minimum size.

For several readings from one device, use [`readings`](configuration.md#more-readings-per-device)
on a single badge instead of several badges side by side.

### Minimum overlay size

**Project → View → Size → Stop shrinking below** stops badges and labels shrinking once the plan is
narrower than a width in pixels:

```yaml
overlayScale: plan
overlayMinWidth: 800
```

Here a 14-unit room name on a 980-unit canvas stays about 11px tall on any plan narrower than
800px. The drawing keeps shrinking, so badges can start to overlap; pick a width that leaves room.
It applies to **Canvas units** only. Zero turns it off, and the maximum is 4000.

## Compact header

`compactHeader: true` puts the title in a small chip inside the plan's top-left corner and the
floor buttons in a row beside it, which saves the height of a card header:

```yaml
type: custom:easy-floorplan-card
title: Ground floor
compactHeader: true
```

The title then sits over the drawing, so leave room for it. In the editor it is
**Project → View → Size → Compact header**.

## Rotation that follows the screen

`rotation` turns the card by `90`, `180` or `270` degrees. Set a different rotation for portrait
and landscape screens, under **Project → View → Rotation** or in YAML:

```yaml
type: custom:easy-floorplan-card
rotation: 0            # used where no override is set
rotationPortrait: 270  # phones
rotationLandscape: 0   # desktop, wall tablet
```

- It follows the screen, not the shape of the card. It updates when you turn the device; on some
  older WebViews only when the page loads.
- `0` is a real value: `rotationLandscape: 0` keeps the plan unrotated in landscape.
- The editor always shows the plan as drawn.
- Icons and labels stay upright. Anything with its own **angle** turns with the plan. Use `360`
  instead of `0` for something that lies along a horizontal wall.
- Ripples and spots keep pointing at the same part of the room.

![The same sensor at every rotation: before, the cone stays pointing up the screen while the wall moves; after, it follows the wall](img/ripple-direction-rotation.png)

<a id="isometric-view"></a>

## Live appearance and view controls

**Show view controls**, under **Project → View → View**, puts these buttons on the card. New plans
have it on.

- **2D / 3D** switches the view.
- **Normal / Line art** switches the drawing style.
- **Rotate left / right** turns the plan by 90°. In 3D the house turns smoothly.
- **Reset view** goes back to the saved view and zooms out.

![Live line art with view controls and simulated devices](img/line-art-live-desktop.png)

On a [narrow screen](img/line-art-live-mobile.png) the buttons wrap.

```yaml
view: 3d
appearance: line-art
showViewControls: true
```

`view` and `appearance` set how the card starts. What someone picks with the buttons lasts until
the card reloads and does not change your saved plan.

**Line art** draws dark lines on white. Devices, actions, light pools and state colors stay live.
Sunlight, moonlight and night dimming are off while it is on, and background images turn gray.

With the controls on, a long narrow plan looks slightly smaller in 3D, because the card leaves room
for every angle. With your system's *reduce motion* setting on, turns are instant.

![A smooth 90-degree turn with simulated entities](../assets/issue-354/rotation-after.gif)

## SVG export

**Project → View → View → Allow SVG download** adds a download button to the view controls, or an
**Export SVG** button below the plan when the controls are off:

```yaml
showExport: true
```

It saves the floor on show as line art, in the current view and rotation. It always includes the
whole plan, even while you are zoomed into a room. The file needs no other files or fonts, so you
can print it or put it in a document.

![Downloaded 3D line-art example](img/line-art-example.svg)

It contains walls, doors, windows, furniture and room names, with swing doors open and windows
closed. It leaves out devices, readings, free text, lighting and background images.

## 3D view

<a name="detailed-3d-furniture"></a><a name="isometric-rendering"></a><a name="wall-height"></a>
See [3D view](floors-and-3d.md#3d-view), [Wall height](floors-and-3d.md#wall-height) and
[Detailed 3D furniture](floors-and-3d.md#detailed-3d-furniture).

## Moving between rooms

Tap a room to zoom into it and tap again to zoom out. `roomFocus` adds previous and next buttons,
and lets the arrow keys move between rooms:

```yaml
roomFocus: true
```

```yaml
roomFocus:
  controls: true             # show the buttons (default)
  interval: 10               # move on every 10 seconds
  rooms: [kitchen, living]   # the order; by default the floor's own
```

- With the plan focused, the arrow keys move between rooms and **Escape** returns to the whole
  plan.
- `interval` makes a slow tour for a wall tablet. A tap or key press restarts the count. Add
  `controls: false` for a screen nobody touches.
- A room's own `zoom` and
  [devices that only appear up close](behavior.md#devices-that-only-appear-up-close) work as they
  do when you tap a room.

![Whole plan, then the living room, then the kitchen](img/room-focus-steps.png)

<a name="what-focusing-a-room-does-to-the-badges"></a>

### Badge size while zoomed

By default, badges keep their size when you zoom into a room and only the space between them grows.
`zoomedOverlayScale` changes that:

| Value | Badges in a zoomed room | Use it to |
| --- | --- | --- |
| `1` (default) | Same size, further apart | Separate devices that sit close together |
| `auto` | Grow with the room, as crowded as on the whole plan | Read a device more easily |
| A number, such as `2` | That many times larger; they can overlap | Choose the exact size for a wall tablet |

```yaml
zoomedOverlayScale: auto
```

![Full plan, focused with the default, and focused with auto](img/zoomed-badge-size.png)

## Zoom buttons and dragging

`zoomControls` lets people zoom anywhere on the plan, not only into rooms. In the editor it is
**Zoom buttons and dragging**, beside the room arrows.

```yaml
zoomControls: true
```

| To | Do this |
| --- | --- |
| Zoom | **+** and **−**, up to 10×; Ctrl and the mouse wheel; or pinch with two fingers |
| Move around | Drag the zoomed plan with the mouse or one finger |
| See the whole plan again | **Escape** with the plan focused, or the zoom-out button |

On the whole plan, one finger and the plain mouse wheel still scroll the dashboard. Taps and holds
on devices work as before. Badges follow
[`zoomedOverlayScale`](#badge-size-while-zoomed).

## Styling hooks (card-mod)

Style any part of the plan with [card-mod](https://github.com/thomasloven/lovelace-card-mod). Each
element carries its config `id` as `data-id`, and a class for its type:

| Element | Class | Attributes |
| --- | --- | --- |
| Area (fill) | `fp-area` | `data-id`, `data-entity` |
| Dead space | `fp-dead-space` (hatch lines: `fp-dead-space-line`) | — |
| Area (outline) | `fp-area-border` | `data-id`, `data-entity` |
| Furniture | `fp-furniture`, `fp-furniture-<type>` | `data-id`, `data-entity` |
| Door / window / skylight / passage | `fp-opening`, `fp-opening-door` \| `fp-opening-window` \| `fp-opening-skylight` \| `fp-opening-passage` | `data-id`, `data-entity` |
| Wall | `wall`, `fp-wall` | `data-id` |
| Device | `item`, `fp-item` (plus `offline` while its entity has dropped out) | `data-id`, `data-entity`, `data-kind` |
| Text | `text`, `fp-text` | `data-id` |
| Room name | `area-label` | — |
| Tracker | `tracker`, `fp-tracker` | `data-id` |

```yaml
type: custom:easy-floorplan-card
card_mod:
  style: |
    /* One specific room */
    .fp-area[data-id="area_a5r5nwl"] { fill: #62f202; fill-opacity: 0.35; }
    /* Every sofa on the plan */
    .fp-furniture-sofa { opacity: 0.5; }
    /* The element bound to one entity, whatever kind it is */
    [data-entity="light.kitchen"] { filter: drop-shadow(0 0 6px gold); }
```

- **A room is two elements** with the same `data-id`: the fill and the outline. Limit `fill` rules
  to `.fp-area`, or the outline fills in too. Style the outline with `.fp-area-border`.
- **Dead spaces** have no `data-id`. Style them all with `.fp-dead-space` and
  `.fp-dead-space-line`.
- **Plan-wide settings** are classes on the stage: `press-scale` to `press-none`, and
  `offline-dim`, `offline-strike` or `offline-none`. The color of the offline mark is
  `--fp-offline-mark`.
- **Ids stay the same** when you edit the plan. Class names are stable too, but the SVG inside an
  element can change between releases, so style the element itself.

You do not need CSS to color a room from a sensor; see [Area](configuration.md#area). To restyle
the whole plan, use the [skin variables](#rolling-your-own).
