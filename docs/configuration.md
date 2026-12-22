# Configuration reference

Every key the card accepts, with one line on each. The editor writes these for you. The other
guides explain how to use them.

Back to the [README](../README.md).

- [Writing coordinates in YAML](#writing-coordinates-in-yaml)
- [Top level](#top-level) and [history replay](#history-replay)
- [Floor](#floor), [wall](#wall), [opening](#opening-door--window--skylight--passage),
  [device](#item-device), [text](#text), [furniture](#furniture), [tracker](#tracker),
  [area](#area) and [roof](#roof)
- [Example](#example)

## Writing coordinates in YAML

Quote the lowercase **key** `'y'` wherever you write a coordinate, including
openings, devices, furniture, text, trackers, area points and the floor switcher:

```yaml
'x': 480
'y': 141
```

Home Assistant's YAML 1.1 editor can interpret both unquoted `y` and `Y` as
boolean `true`, saving the coordinate as `'true': 141`. Replace that key with
`'y': 141`; quoting the value or using uppercase `'Y'` does not fix the key.
The card and visual editor report the affected configuration path when a
required `y` is missing or is not a finite number. The visual editor creates
the lowercase property and Home Assistant quotes it when writing YAML.

The examples also quote `'x'` for consistency. This is optional: unquoted `x`
is safe, and Home Assistant's YAML serializer may remove those unnecessary
quotes when saving while retaining the required quotes around `'y'`.

## Top level

### Canvas and floors

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `type` | string | — | `custom:easy-floorplan-card` |
| `title` | string | — | Card title. |
| `width`, `height` | number | `1000`, `600` | Canvas size, in canvas units. |
| `grid` | number | `20` | Gap between grid lines, in canvas units. |
| `snap` | number | the grid | Snap step in canvas units. `0` places freely. |
| `background` | string | from the skin | Canvas color. |
| `floors` | [Floor](#floor)[] | — | The floors, from the bottom up. |
| `defaultFloor` | string | first floor | Id of the floor shown first. |
| `floorSwitcher` | object | top-right corner | `style`: `default` or `buttons`. `layout`: `auto`, `horizontal` or `vertical`. `x`, `y`: position. See [Floor switcher](floors-and-3d.md#floor-switcher). |
| `floorSummary` | object | off | `enabled`, `metrics` and `decimals`. See [Floor summaries](floors-and-3d.md#floor-summaries). |
| `symbols` | map | — | Your own furniture symbols. See [Drawing your own](elements.md#drawing-your-own). |
| `historyReplay` | object | off | See [History replay](#history-replay). |

Without `floors`, the card reads `walls`, `openings`, `items`, `texts`, `furniture`, `trackers`,
`areas`, `roofs` and `panels` from the top level, as one floor. Once you list a floor, it reads them
from each floor instead. [Screens](elements.md#screens),
[light layers](lighting.md#rendered-light-layers) and
[overlays](lighting.md#things-that-come-and-go-overlays) always need `floors:`.

### Look

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `skin` | string | `default` | `default`, `odnetnin`, `pastel` or `tron`. See [Skins](appearance.md#skins). |
| `palette` | [Palette](#palette)[] | — | Named colors. See [Named colors](appearance.md#named-colors). |
| `roomTints` | `auto` \| `off` | `off` | A soft tint for each room without its own color. See [Room tints](appearance.md#room-tints). |
| `appearance` | `normal` \| `line-art` | `normal` | Drawing style. See [View controls](appearance.md#live-appearance-and-view-controls). |
| `compactHeader` | boolean | `false` | Title inside the plan. See [Compact header](appearance.md#compact-header). |
| `overlayScale` | `plan` \| `fixed` | `fixed`; new plans are created with `plan` | Size badges and labels in canvas units or screen pixels. See [Overlay scale](appearance.md#overlay-scale). |
| `overlayMinWidth` | number | — | Plan width in pixels below which badges stop shrinking. See [Minimum overlay size](appearance.md#minimum-overlay-size). |
| `pressEffect` | `scale` \| `ripple` \| `flash` \| `none` | `scale` | What a device does when pressed. See [Press feedback](elements.md#press-feedback). |
| `offlineStyle` | `dim` \| `strike` \| `none` | `dim` | How an offline device looks. See [Offline devices](behavior.md#offline-devices). |
| `showDeadSpaces` | boolean | `false` | Hatch closed-off spaces. See [Dead spaces](behavior.md#dead-spaces). |

### View and zoom

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `view` | `2d` \| `3d` | `2d` | See [3D view](floors-and-3d.md#3d-view). |
| `projection` | `plan` \| `iso` | `plan` | Older name for `view`. `iso` means 3D when `view` is not set. |
| `rotation` | number | `0` | Turn the card by `90`, `180` or `270` degrees. |
| `rotationPortrait`, `rotationLandscape` | number | `rotation` | Rotation for a portrait or landscape screen. See [Rotation](appearance.md#rotation-that-follows-the-screen). |
| `showViewControls` | boolean | `false`; new plans have it on | Buttons for 2D/3D, line art and rotation. See [View controls](appearance.md#live-appearance-and-view-controls). |
| `showExport` | boolean | `false` | Offer an SVG download. See [SVG export](appearance.md#svg-export). |
| `wallHeight` | number | `60` | Wall height in 3D, `0` to `400` canvas units. |
| `wallOpacity` | number | `1` | Wall opacity in 3D, `0` to `1`. |
| `furniture3d` | boolean | `false` | Detailed furniture models. See [Detailed 3D furniture](floors-and-3d.md#detailed-3d-furniture). |
| `furnitureSeparateSection` | boolean | `false` | Cut furniture at its own height instead of the wall height. |
| `furnitureSectionHeight` | number | `180` | That height, `0` to `400` canvas units. |
| `zoomControls` | boolean | `false` | Zoom buttons, dragging and pinch zoom. See [Zoom buttons and dragging](appearance.md#zoom-buttons-and-dragging). |
| `roomFocus` | boolean \| object | — | Buttons to move between rooms. Object: `controls` (default `true`), `interval` (2 to 600 seconds) and `rooms`. See [Moving between rooms](appearance.md#moving-between-rooms). |
| `zoomedOverlayScale` | number \| `auto` | `1` | Badge size in a zoomed room. See [Badge size while zoomed](appearance.md#badge-size-while-zoomed). |

### Light

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `sunDimming` | boolean | `false` | Dim the plan at night. See [Follow the sun](lighting.md#follow-the-sun). |
| `sunBrightnessMin`, `sunBrightnessMax` | number | `0.45`, `1` | Brightness at night and in full daylight, `0` to `1`. |
| `sunlight` | boolean | `false` | Sun through windows and open doors. See [Sunlight](lighting.md#sunlight). |
| `north` | number | `0` | Where north points, in degrees clockwise from the top of the canvas. |
| `sunBearing` | number | the real sun | Pin the sun at this compass bearing. |
| `sunReach` | number | `0.34` | How far sunlight reaches, as a share of the plan's shorter side. `0.02` to `1.5`. |
| `sunShade` | boolean | `true` | Darken what the sun does not reach. |
| `sunlightColor`, `sunShadeColor` | string | warm white, black | Color of the sunlight and of the shade. |
| `skylightDrop` | number | `0.55` | How far a skylight's patch of sun moves before it lands, as a share of `sunReach`. `0` to `4`. See [Skylights](lighting.md#skylights). |
| `moonlight` | boolean | `false` | Moonlight at night. Needs `sunlight` following the real sun. See [Moonlight](lighting.md#moonlight). |
| `ambientDaylight` | boolean | `false` | Soft light from the sky. See [Ambient daylight](lighting.md#ambient-daylight). |
| `cloudCoverEntity` | string | — | Weather entity or cloud cover sensor. See [Clouds](lighting.md#clouds). |

### Palette

One entry for each [named color](appearance.md#named-colors).

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `name` | string | — | Name in the dropdown. `Warm white` becomes `var(--fp-color-warm-white)`. |
| `color` | string | — | Any color the card accepts: hex, a CSS name, `rgb()`, `color-mix()` or a theme `var()`. |

An entry without a valid name or color is ignored. If two names give the same reference, the first
one counts.

## History replay

`historyReplay` adds a **Replay** button that plays back your Home Assistant history on the plan.

```yaml
historyReplay:
  enabled: true
  lookbackSeconds: 7200
  numericSteps: 25
```

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `enabled` | boolean | `false` | Show the **Replay** button. |
| `lookbackSeconds` | number | `3600` | How far back replay starts, in seconds. |
| `defaultSpeed` | number | automatic | Seconds of history per real second. `1` is real time. |
| `numericSteps` | number | — | Thin out sensor readings to this many levels, so a busy plan loads faster. On/off states are never thinned. |
| `debug` | boolean | `false` | Log replay to the browser console. |

Press **Replay** to load the history and start at the beginning of it. The clock in the panel shows
the time you are looking at. The **live** button closes replay and goes back to the present.

Choose **Show log** and click a row to jump to that event, or tab to it and press **Enter** or
**Space**. Dragging across the text selects it without moving the playhead.

In the expanded timeline, click a sensor's label to hide it, and click it again or choose
**Show all** to bring it back. A sensor shows at most 150 markers, for its largest changes; replay
still plays every value.

## Floor

Manage floors with the **Floor** control in the editor; see
[Add a floor](editor-tasks.md#add-a-floor).

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `id`, `name` | string | — | Id and name. |
| `short` | string | `name` | Short name for the floor button. |
| `color` | string | accent color | Color of the button while the floor is on show. |
| `haFloor` | string | — | Id of the linked Home Assistant floor. |
| `level` | number | see the guide | Storey number: `0` ground, `1` above it, `-1` basement. See [The whole house in 3D](floors-and-3d.md#the-whole-house-in-3d). |
| `isOutdoor` | boolean | `false` | An outdoor floor, which shows the whole house in 3D. |
| `sectionFacing` | number | — | Makes the floor a vertical section, seen looking toward this compass bearing. See [Sunlight on a section](lighting.md#sunlight-on-a-section). |
| `summary` | object | — | See [Floor summaries](floors-and-3d.md#floor-summaries). |
| `image` | string | — | Background image, such as `/local/floorplan.png`. |
| `imageDark` | string | — | Background image for dark mode. |
| `imageInvertDark` | boolean | `false` | Invert `image` in dark mode, if there is no `imageDark`. |
| `imageOpacity` | number | `1` | `0` to `1`. |
| `imageFit` | `stretch` \| `contain` \| `cover` | `stretch` | Fill the canvas, fit inside it, or fill it and crop. |
| `lightLayers` | object[] | — | See [Rendered light layers](lighting.md#rendered-light-layers). |
| `overlays` | object[] | — | See [Things that come and go](lighting.md#things-that-come-and-go-overlays). |
| `screens` | object[] | — | A media player's picture on a TV. See [Screens](elements.md#screens). |
| `panels` | object[] | `[]` | See [Callout panels](callout-panels.md). |
| `walls`, `openings`, `items`, `texts`, `furniture`, `trackers`, `areas`, `roofs` | lists | `[]` | The elements on the floor, described below. |

<a name="screens"></a>
Add `?floor=` and a floor's `id` or `haFloor` to a dashboard address to open that floor, for example
`/dashboard-home/0?floor=basement`.

If a `contain` or `cover` image looks distorted, make `width` and `height` closer to the shape of
the card on screen.

## Wall

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `id` | string | — | Unique id. |
| `x1`, `y1`, `x2`, `y2` | number | — | The two ends. |
| `thickness` | number | `8` | Up to `10`. |
| `height` | number | `wallHeight` | Height in 3D, `0` to `400`. See [Wall height](floors-and-3d.md#wall-height). |
| `kind` | `wall` \| `railing` | `wall` | See [Balcony railings](elements.md#balcony-railings). |
| `locked` | boolean | `false` | See [Locking elements](editor.md#locking-elements-in-place). |

## Opening (door / window / skylight / passage)

See [Doors, windows, skylights & passages](elements.md#doors-windows-skylights--passages).

### Position and shape

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `id` | string | — | Unique id. |
| `type` | `door` \| `window` \| `skylight` \| `passage` | — | See [Roof windows](elements.md#roof-windows) and [Passages](elements.md#passages). |
| `x`, `y` | number | — | Center. |
| `length` | number | — | Length along the wall. For a skylight, its longer side. |
| `angle` | number | — | Rotation in degrees. |
| `motion` | `swing` \| `slide` \| `roll` \| `awning` \| `fixed` | `swing` | How it opens. See [Motion](elements.md#motion). |
| `sliderStyle` | `single` \| `bypass` \| `biparting` \| `biparting-bypass` \| `converging` | `single` | How the panels of a sliding opening move. |
| `sash` | `single` \| `double` | window `double`, door `single` | Number of hinged leaves. |
| `sashSpan` | number | `1` | Share of the opening the leaf covers, `0.05` to `1`. The rest is fixed. |
| `flipH` | boolean | `false` | Hinge on the other side, or slide the other way. |
| `flipV` | boolean | `false` | Open into the other room. |
| `panes` | object[] | — | Stacked window panes. See [Multipane windows](elements.md#multipane-windows). |
| `panels` | object[] | — | Glazed or solid door panels. See [Door panels](elements.md#door-panels). |
| `glazed` | boolean | `true` for windows and skylights | Lets light through when shut. Set `true` on a patio door. |
| `sill` | number | `0.35` | Windows: height of the sill in 3D, as a share of the wall height. `0` to `0.8`. |
| `openingHeight` | number | to the wall top | Windows: height of the glass in 3D, in canvas units. |
| `width` | number | 0.62 × `length` | Skylights: the shorter side. |
| `ceilingHeight` | number | `1` | Skylights: ceiling height, where `1` is an ordinary storey. `0.1` to `8`. See [Skylights](lighting.md#skylights). |
| `locked` | boolean | `false` | See [Locking elements](editor.md#locking-elements-in-place). |

### Sensors and shutters

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `entity` | string | — | Contact sensor, cover or [lock](behavior.md#doors-on-locks) that opens and closes it. |
| `secondaryEntity` | string | `entity` | Sensor for the second leaf. |
| `invert` | boolean | `false` | Swap open and closed. |
| `tiltEntity` | string | — | Tilt sensor. See [Tilt-and-turn windows](elements.md#tilt-and-turn-windows). |
| `tiltThreshold`, `tiltFull` | number | `2`, `5` | Degrees at which the window counts as tilted, and as fully tilted. |
| `shutterEntity` | string | — | Cover or contact of a [shutter](elements.md#shutters), or of a skylight's blind. |
| `shutterStyle` | `swing` \| `roll` | from the entity | Hinged panels or a roll-up. A contact gives `swing`, a cover `roll`. |
| `shutterSecondaryEntity` | string | — | Sensor for the other panel of a hinged shutter. |
| `shutterInvert` | boolean | `false` | Swap open and closed for the shutter. |
| `shutterFlipV` | boolean | `false` | Put hinged shutters on the other side of the wall. |
| `sunlight` | boolean | `true` | `false` blocks sunlight, moonlight and ambient daylight. |

### Colors, icons and taps

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `activeColor` | string | primary color | Color while open. |
| `inactiveColor` | string | wall color | Color while closed. See [Colors for on and off](behavior.md#colors-for-on-and-off). |
| `shutterActiveColor` | string | `activeColor` | Shutter color while open. |
| `frameColor` | string | light | Color of the frame and glazing bars in 3D. |
| `showIcon` | boolean | `false` | Show a badge for the opening's entity. |
| `icon` | string | from the entity | Icon on that badge. |
| `showShutterIcon` | boolean | `true` with an `entity` | Show a badge for the shutter. |
| `shutterIcon` | string | from the entity | Icon on that badge. |
| `tapTarget` | `opening` \| `shutter` | `opening` | Which of the two entities a tap acts on. Hold acts on the other. |
| `tap_action` | ActionConfig | toggle a cover, else more-info | Lovelace action. |
| `hold_action` | ActionConfig | the shutter's more-info, if both are bound | Lovelace action. |
| `double_tap_action` | ActionConfig | — | Lovelace action. |

### Tilt-and-turn windows

See [Tilt-and-turn windows](elements.md#tilt-and-turn-windows).

## Item (device)

See [Devices](elements.md#devices).

### Entity and position

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `id` | string | — | Unique id. |
| `entity` | string | — | Entity to show. Without one the device is a plain badge. |
| `attribute` | string | — | Show this attribute instead of the state. |
| `readings` | object[] | — | More readings: `{ entity?, attribute?, showState? }`. See [More readings per device](elements.md#more-readings-per-device). |
| `secondaryEntity`, `secondaryAttribute` | string | — | Older form of the first reading. Use `readings`. |
| `x`, `y` | number | — | Position. |
| `angle` | number | `0` | Rotation in degrees. |
| `elevation.from` | number | `0` | Height above the floor in 3D, `0` to `10000` canvas units. |
| `follow` | object | — | Move with a room sensor. See [Follow a room](elements.md#follow-a-room). |
| `tap_action` | ActionConfig | toggle or more-info | Lovelace action. Lights, switches, fans and `input_boolean`s toggle. |
| `hold_action`, `double_tap_action` | ActionConfig | — | Lovelace actions. |
| `locked` | boolean | `false` | See [Locking elements](editor.md#locking-elements-in-place). |

### Badge and icon

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `badgeContent` | `icon` \| `value` \| `picture` \| `none` | `icon` | What the badge holds. See [Badges](elements.md#badges). |
| `badgeEntity` | `primary` \| number | first with a number | Which reading a value badge shows: the device, or a position in `readings` from `0`. |
| `badgeDecimals` | `0` to `3` \| `auto` | rounded | Decimals in a value badge. `auto` follows Home Assistant's display precision. |
| `fill` | boolean \| `{ min?, max? }` | — | Fill the icon by the reading. `true` means 0 to 100. |
| `picture` | string | the entity's picture | Image for a picture badge. See [Profile pictures](elements.md#profile-pictures). |
| `icon` | string | from the entity | Icon. |
| `iconAnimation` | `auto` \| `none` \| `spin` \| `pulse` | `auto` | Movement while active. `auto` spins fans and pulses media players and vacuums. |
| `size` | number | `34` | Badge diameter. |
| `kind` | string | from the entity | Picks the default icon: `light`, `switch`, `sensor`, `binary_sensor`, `climate`, `cover`, `media_player`, `fan`, `camera`, `lock`, `humidifier`, `vacuum` or `generic`. |
| `stateColor` | rule[] | — | Color and icon by state: `{ state?, above?, color, icon? }`. See [Colors by state](elements.md#colors-by-state). |
| `activeColor` | string | theme color | Badge color while on. |
| `inactiveColor` | string | theme badge | Badge color while off. See [Colors for on and off](behavior.md#colors-for-on-and-off). |
| `showIcon` | boolean | `true` | Deprecated. Use `badgeContent`. |

### Label

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `name` | string | entity name | Name in the label and tooltip. |
| `showName` | boolean | `false` | Show the name. |
| `showState` | boolean | sensors only | Show the device's own state. Readings show regardless. |
| `labelPosition` | `below` \| `above` \| `left` \| `right` \| `auto` | `below` | Where the label sits. See [Labels](elements.md#labels). |
| `labelSize` | number | `12` | Font size. |
| `labelBreak` | boolean | `false` | Put name, state and readings on their own lines. |
| `disableLabelColor` | boolean | `false` | Keep the label in the theme's color. |
| `useCustomLabelColor`, `labelCustomColor` | boolean, string | — | Use a fixed label color instead. |

### Ripple and light

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `display` | `badge` \| `ripple` \| `iconRipple` | `badge` | Badge, rings, or both. See [Presence ripples](elements.md#presence-ripples). |
| `rippleColor` | string | `activeColor` | Color of the rings. |
| `rippleSize` | number | `80` | Largest diameter. |
| `rippleWidth` | number | `360` | Width of the arc in degrees. |
| `rippleDirection` | number | `0` | Where the arc points, in degrees clockwise from the top of the plan. |
| `glow` | boolean | `false` | Cast light on the plan. See [Cast light](lighting.md#cast-light). |
| `glowRadius` | number | `140` | Reach at full brightness, in canvas units. |
| `glowColor` | string | `#ffd9a0` | Color for a light that reports none. |
| `glowWidth` | number | `360` | Below 360, a cone this many degrees wide. See [Spots](lighting.md#spots). |
| `glowDirection` | number | `0` | Where the cone points: `0` up, `90` right. |
| `stripLength` | number | — | Length of an LED strip, from `4`. See [LED strips](lighting.md#led-strips). |
| `stripAngle` | number | `0` | Direction of the strip: `0` right, `90` down. |
| `stripSide` | `both` \| `left` \| `right` | `both` | Which side the strip lights. |

### Hiding a device

See [Visibility](behavior.md#visibility).

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `hideWhenInactive` | boolean | `false` | Hide while the entity is off. |
| `showOnlyWhenZoomed` | boolean | `false` | Show only while its room is zoomed into. |
| `area` | string | the room it is in | Id or name of its room, for `showOnlyWhenZoomed`. |
| `visibility` | condition[] | — | Home Assistant [visibility conditions](behavior.md#visibility-conditions). |
| `enableHideByEntity`, `hide…`, `hideBadge…`, `hideState…` | — | — | Hide the device, badge or state text by another entity. See [Advanced hiding logic](behavior.md#advanced-hiding-logic). |

<a name="follow-a-room"></a><a name="cast-light"></a><a name="led-strips"></a><a name="spots"></a>
A light's `brightness` is shown as a percentage: `128` becomes `50%`.

## Text

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `id` | string | — | Unique id. |
| `x`, `y` | number | — | Position. |
| `text` | string | — | The words. With an `entity`, they go before its value. |
| `entity`, `attribute` | string | — | Show this entity's state or attribute. |
| `size` | number | `16` | Font size. |
| `color` | string | from the skin | Text color. |
| `angle` | number | `0` | Rotation in degrees. |
| `locked` | boolean | `false` | See [Locking elements](editor.md#locking-elements-in-place). |

```yaml
texts:
  # The reading on its own.
  - { id: pv, 'x': 300, 'y': 80, text: "", entity: sensor.pv_output, size: 28 }
  # Words in front of it: "Grid 0.4 kW".
  - { id: grid, 'x': 300, 'y': 130, text: Grid, entity: sensor.grid_power }
  # An attribute rather than the state: "Hall 21.5".
  - { id: hall, 'x': 300, 'y': 180, text: Hall, entity: climate.hall, attribute: current_temperature }
```

Values are formatted as Home Assistant shows them. To round one, set the entity's display precision
there. A missing entity shows `—`.

## Furniture

See [Furniture](elements.md#furniture).

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `id` | string | — | Unique id. |
| `type` | string | — | One of the [built-in symbols](../furniture) or your own. An unknown type draws a plain box. |
| `x`, `y` | number | — | Position. |
| `w`, `h` | number | — | Width and depth. |
| `angle` | number | `0` | Rotation in degrees. |
| `hand` | `left` \| `right` \| `center` | `right` | Mirror the symbol. `center` is for [curtains](elements.md#awnings-and-curtains). |
| `color` | string | gray | Color. |
| `entity` | string | — | Entity for the colors, actions, and awnings and curtains. |
| `activeColor`, `stateColor` | string, rule[] | — | Color while on, and by state, as on a device. |
| `invert` | boolean | `false` | For an awning or curtain whose cover reports 100% when retracted. |
| `height3d` | number | from the model | Height of the 3D model in canvas units, up to `10000`. |
| `elevation.from` | number | from the symbol | [Height above the floor](elements.md#per-piece-mounting-height) of the 3D model. |
| `goToFloor` | `up` \| `down` \| `top` \| `bottom` \| `main` \| `{ floor }` | — | See [Stairs that change floor](behavior.md#stairs-that-change-floor). |
| `tap_action`, `hold_action`, `double_tap_action` | ActionConfig | — | See [Actions on furniture](behavior.md#actions-on-furniture). |
| `showIcon` | boolean | `true` | `false` hides the action icon; the drawing takes the taps. |
| `visibility` | condition[] | — | See [Visibility conditions](behavior.md#visibility-conditions). |
| `locked` | boolean | `false` | See [Locking elements](editor.md#locking-elements-in-place). |

<a name="drawing-your-own"></a><a name="per-piece-mounting-height"></a>
A detailed 3D model ignores `elevation.to`.

## Tracker

See [Live position trackers](elements.md#live-position-trackers).

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `id` | string | — | Unique id. |
| `x`, `y`, `w`, `h` | number | — | The rectangle: top-left corner and size. |
| `angle` | number | `0` | Rotation in degrees. |
| `xSensor`, `ySensor` | object | — | `{ entity, min, max, invert?, presence? }`. `min` and `max` are the readings at the two edges. |
| `presence` | object | — | In a sensor: `{ entity, invert? }`. Hides the marker when clear. |
| `color`, `dotSize` | string, number | primary color, `14` | Color and size of the marker. |
| `locked` | boolean | `false` | See [Locking elements](editor.md#locking-elements-in-place). |

## Area

See [Areas](elements.md#areas).

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `id` | string | — | Unique id. |
| `points` | `{ x, y }[]` | — | The corners, in drawing order. |
| `name` | string | — | Room name. |
| `showName` | boolean | `true` | Show the name. |
| `labelSize` | number | `14` | Size of the name, `8` to `40`. |
| `zoneKind` | string | `indoor` | `lawn`, `patio`, `pool`, `terrace`, `driveway`, `garden` or `courtyard` for an outdoor area. |
| `color` | string | primary color | Fill color. |
| `opacity` | number | `0.25` | Fill opacity. |
| `entity` | string | — | Entity that drives the colors and actions. |
| `activeColor`, `stateColor` | string, rule[] | — | Fill while on, and by state, as on a device. |
| `activeOpacity` | number | `opacity` | Fill opacity while one of those colors applies. |
| `highlight` | `fill` \| `border` \| `both` | `fill` | Where those colors are drawn. |
| `borderColor`, `borderWidth` | string, number | off, `3` | Fixed outline. The width is `4` with `highlight`. |
| `sideWalls` | object | — | Walls of a rectangle room: `top`, `right`, `bottom`, `left`, each `wall`, `divider`, `none` or a list of `{ start, end, state }` from `0` to `1`. |
| `haArea` | string | — | Id of the linked Home Assistant area. |
| `filterEntities` | boolean | `true` | Limit the entity picker of devices in the room to that area. |
| `zoomGesture` | `tap` \| `hold` \| `double_tap` \| `none` | `tap` | What zooms into the room. See [Actions on rooms](behavior.md#actions-on-rooms). |
| `zoom` | number | fits the card, up to `4` | Zoom level, `1` to `10`. |
| `tap_action`, `hold_action`, `double_tap_action` | ActionConfig | — | Lovelace actions. One on the zoom gesture replaces the zoom. |
| `locked` | boolean | `false` | See [Locking elements](editor.md#locking-elements-in-place). |

```yaml
areas:
  # A plain room, linked to an HA area.
  - id: living_room
    name: Living Room
    haArea: living_room
    color: "#26c6da"
    opacity: 0.15
    points: [{ 'x': 100, 'y': 100 }, { 'x': 900, 'y': 100 }, { 'x': 900, 'y': 500 }, { 'x': 100, 'y': 500 }]

  # Lights up green while occupied, lifting to a stronger fill.
  - id: kitchen
    name: Kitchen
    entity: binary_sensor.kitchen_occupancy
    activeColor: "#4caf50"
    opacity: 0.12
    activeOpacity: 0.35
    points: [{ 'x': 100, 'y': 500 }, { 'x': 500, 'y': 500 }, { 'x': 500, 'y': 900 }, { 'x': 100, 'y': 900 }]

  # Outline only: the hall's own walls turn green, its fill never changes.
  - id: hall
    name: Hall
    entity: binary_sensor.hall_occupancy
    activeColor: "#4caf50"
    highlight: border
    points: [{ 'x': 500, 'y': 100 }, { 'x': 900, 'y': 100 }, { 'x': 900, 'y': 500 }, { 'x': 500, 'y': 500 }]

  # Thresholded: the whole room reddens as air quality drops.
  - id: study
    name: Study
    entity: sensor.study_co2
    stateColor:
      - { above: 1200, color: "#e1243b" }
      - { above: 800, color: "#ff9300" }
      - { color: "#58d32f" }
    points: [{ 'x': 500, 'y': 500 }, { 'x': 900, 'y': 500 }, { 'x': 900, 'y': 900 }, { 'x': 500, 'y': 900 }]
```

## Roof

See [Roofs](floors-and-3d.md#roofs).

| Key | Type | Default | What it does |
| --- | --- | --- | --- |
| `id` | string | — | Unique id. |
| `type` | `gable` \| `hip` \| `shed` \| `flat` | — | Shape. |
| `points` | `{ x, y }[]` | — | The corners, in drawing order. |
| `height` | number | 60% of the wall height; `8` if flat | Height of the ridge above the eaves, or thickness of a flat roof. |
| `overhang` | number | `0` | How far it extends past its outline. |
| `ridge` | `horizontal` \| `vertical` | the longer side | Ridge direction, for a gable or hip roof. |
| `highSide` | `top` \| `right` \| `bottom` \| `left` | `top` | High edge of a shed roof. |
| `elevation` | number | top of the walls | Height of the eaves. |
| `color` | string | `#8d6e63` | Roof color. |
| `locked` | boolean | `false` | See [Locking elements](editor.md#locking-elements-in-place). |

## Example

```yaml
type: custom:easy-floorplan-card
title: Living Room
width: 1000
height: 600
grid: 20
background: "#fafafa"
walls:
  - { id: w1, x1: 100, y1: 100, x2: 900, y2: 100 }
  - { id: w2, x1: 900, y1: 100, x2: 900, y2: 500 }
  - { id: w3, x1: 900, y1: 500, x2: 100, y2: 500 }
  - { id: w4, x1: 100, y1: 500, x2: 100, y2: 100 }
openings:
  # Swings open when the contact opens.
  - { id: d1, type: door, 'x': 300, 'y': 500, length: 80, angle: 0,
      entity: binary_sensor.front_door, activeColor: "#ef5350" }
  - { id: win1, type: window, 'x': 600, 'y': 100, length: 140, angle: 0 }
  # An open doorway: the gap in the wall, and nothing drawn in it.
  - { id: arch1, type: passage, 'x': 100, 'y': 300, length: 90, angle: 90 }
  # A roof window over the middle of the room: no wall, two sides, and a
  # blind that is what darkens the room under it.
  - { id: sky1, type: skylight, 'x': 500, 'y': 300, length: 100, width: 60, angle: 0,
      entity: cover.velux, shutterEntity: cover.velux_blind }
items:
  - { id: i1, entity: light.living_room, 'x': 240, 'y': 200, kind: light, glow: true }
  - { id: i2, entity: binary_sensor.presence, 'x': 380, 'y': 380, kind: binary_sensor,
      display: iconRipple, rippleColor: "#26c6da", rippleSize: 120 }
  - { id: i3, entity: sensor.living_room_temperature,
      readings: [ { entity: sensor.living_room_humidity } ],
      'x': 700, 'y': 380, kind: sensor, showState: true }
furniture:
  - { id: f1, type: sofa, 'x': 250, 'y': 420, w: 170, h: 72, angle: 0 }
texts:
  - { id: t1, 'x': 500, 'y': 60, text: Living Room, size: 22 }
areas:
  - id: a1
    name: Living Room
    haArea: living_room
    color: "#26c6da"
    opacity: 0.15
    points: [{ 'x': 100, 'y': 100 }, { 'x': 900, 'y': 100 }, { 'x': 900, 'y': 500 }, { 'x': 100, 'y': 500 }]
trackers:
  - id: pet
    'x': 120
    'y': 130
    w: 760
    h: 350
    color: "#26c6da"
    # `presence` hides the marker when the room is empty.
    xSensor:
      { entity: sensor.radar_x_distance, min: 0, max: 7.6,
        presence: { entity: binary_sensor.living_room_presence } }
    ySensor:
      { entity: sensor.radar_y_distance, min: 0, max: 3.5,
        presence: { entity: binary_sensor.living_room_presence } }
```

## More readings per device

<a name="bound-but-not-printed"></a><a name="readings-ignore-the-devices-show-state"></a><a name="one-list-not-two-mechanisms"></a>
See [More readings per device](elements.md#more-readings-per-device).
