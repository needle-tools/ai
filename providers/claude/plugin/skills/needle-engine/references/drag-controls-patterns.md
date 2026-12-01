# DragControls patterns

Tested setups for common interactive objects. Field reference: [drag-controls.md](drag-controls.md). Each pattern lists only the settings that differ from the defaults; enum names are the TS ones.

**Unity vs. code defaults differ** (see [Defaults](drag-controls.md#defaults-unity-vs-code)). The values below are what the Unity components carry. In code, also set `rotation`, `allowScaling` and `xrHold` explicitly.

Only `DragControls`, `DragTarget` and `Duplicatable` are engine components. Where a setup needs game logic (rules, scoring, a machine reacting to its controls), the patterns describe what that script does with the engine API, so you can write it in a few lines.

## Table of Contents
- [How the pieces combine](#how-the-pieces-combine)
- [Controls: buttons, switches, knobs, levers, sliders](#controls)
- [Doors, lids, drawers, windows](#doors-lids-drawers-windows)
- [Furniture and room decoration](#furniture-and-room-decoration)
- [Handles that drive another object](#handles-that-drive-another-object)
- [Resizing](#resizing)
- [Rotation-only objects](#rotation-only-objects)
- [Containers and carrying contents](#containers-and-carrying-contents)
- [Board games and puzzles](#board-games-and-puzzles)
- [Snapping parts together (bricks, stacking crates)](#snapping-parts-together)
- [Machines: slots + controls + a script](#machines)
- [Script glue](#script-glue)
- [Pitfalls](#pitfalls)

---

## How the pieces combine

- **One object can carry both** a `DragControls` and a `DragTarget`. It's then a movable receiver: a pot that takes vegetables, a crate that takes another crate, a brick that takes bricks, a drawer that holds items.
- **Children with their own `DragControls`** are separate grips. A press goes to the nearest control under the pointer, so a drawer opens without moving its commode and the lid of a chest swings without carrying the chest.
- **`customTransform`** splits grip and moved object. A small icon or handle mesh is what you grab, and another object moves, turns or resizes. Several grips can drive one object.
- **`holding.parentOnDrop`** on a `DragTarget` makes contents ride along with the target: items in a drawer, weights on a balance pan, arrows on a ballista. **`holding.occupants` / `holding.areaOccupants`** keep their rigidbodies kinematic while they're held.
- **In-place modes never enter targets.** Only moving modes (planes, `SnapToSurfaces`, `Attached`, `HitNormal`, `DynamicViewAngle`) can be dropped into a `DragTarget`. A drawer can still *be* a target.
- **`dragTargets` defaults to `Disallow`.** Anything meant to go into a `DragTarget` needs `Allow` or `Require`.
- **`dragTargets = Require`** + a target = "only valid places". A miss returns the object to where it was picked up.
- **Filters on a `DragTarget` combine with AND**: `filter.objects`, `filter.mask` (layers, matched against `object.layers.mask`), `filter.tags`. Put each family of objects on its own layer (vegetables, arrows, bricks, crates) and set `filter.mask` to that layer, so pots don't take bricks.

## Controls

All are in-place modes on a child of the device; the device itself has no `DragControls` (or a separate one for moving it).

| Control | Settings |
|---|---|
| **Push button** (springs back) | `Slide`, `slide.axis` = press direction, `slide.max = 0.003` (sign = direction; parent units), `slide.snapMode = None`, `slide.engageThreshold = 0.001`, `returning.mode = Rest`. Read "pressed" as `normalizedValue > 0.5`. |
| **Two-position switch** | `Slide`, `slide.max = -0.0045`, `slide.snapMode = Steps`, `slide.steps = 1`. `slide.steps` counts the segments the travel is split into, so `1` stops only at the two ends. |
| **Three-position switch** (AM/FM/tape) | same, `slide.steps = 2`. `normalizedValue` reads `0`, `0.5`, `1`. |
| **Lever with two states** | `HingeRotate`, `hinge.axis = Z`, `hinge.rangeAngle = -40`, `hinge.snapMode = Steps`, `hinge.steps = 1`, `engage.angleThreshold = 15`. Read it as on/off: `lever.valueChangedNormalized.addEventListener(v => setOn(v > 0.5))`. |
| **Volume / tuning knob** (limited) | `HingeRotate`, `hinge.axis = Z`, `hinge.startAngle = 90`, `hinge.rangeAngle = -180`. Read `normalizedValue` as `0…1`. |
| **Stove dial with 6 clicks** | `HingeRotate`, `hinge.axis = Z`, `hinge.rangeAngle = -360` (free spin), `hinge.normalizedRangeAngle = 300` (reads `1` at 300°), `hinge.snapMode = Steps`, `hinge.steps = 6`. |
| **Linear slider** driving a light | `Slide`, `slide.axis = Z`, `slide.min = 1.54`, `slide.max = 0` (min > max is allowed; it only decides which end reads `0`), `slide.snap = 0.2`. `valueChangedNormalized` → `light.intensity`. |
| **Turntable tonearm** | `HingeRotate`, `hinge.axis = Y`, `hinge.rangeAngle = -38`. The script reads the angle and plays when it's inside a window. |

`slide.axis` and `hinge.axis` are in the **parent's** space. For buttons on a rotated device, pick the parent axis that points into the device, not the world axis.

## Doors, lids, drawers, windows

| Object | Settings |
|---|---|
| **Self-closing door** | `HingeRotate`, `hinge.rangeAngle = -130`, `engage.angleThreshold = 11` + `engage.elastic` (stiff at first), `returning.mode = Rest`, `returning.duration = 3`, a `returning.curve` that eases in. Optionally add `Rigidbody` + `HingeJoint` (`useLimits`, limits `-130…0`). |
| **Casement / top-hung window sash** | `HingeRotate`, `hinge.axis = Z` (side-hung, `hinge.rangeAngle = ±98`) or `X` (top-hung, `hinge.rangeAngle = 73`). Each sash is its own child. |
| **Oven door** grabbed by its handle only | `HingeRotate`, `hinge.rangeAngle = 82`, `hinge.snapMode = Ends`, `snapping.angleSnap = 10` (falls shut/open near the ends), `grab.mode = Custom`, `grab.points = [handle]`, `checkForCollider = PathAndDestination` (doesn't swing through the pulled-out rack). |
| **Oven rack / baking sheet** | `Slide`, `slide.axis = Z`, `slide.max = 0.32`, `checkForCollider = PathAndDestination`. The rack also has a `DragTarget` (`snapping.whenPointedAt`, `snapping.rotation = false`, `holding.parentOnDrop`) for pots. |
| **Drawer that holds things** | `Slide`, `slide.axis = Z`, `slide.max = 0.36` **plus** `DragTarget` `mode = Area`, `area.region = <child box>`, `area.fit = AutoFit`, `snapping.whenPointedAt`, `holding.parentOnDrop`, `holding.areaOccupants`. Items put in ride out with the drawer. |
| **Chest lid** | Child of the movable chest: `HingeRotate`, `hinge.rangeAngle = -176`. The chest itself: `SnapToSurfaces` + `DragTarget` Area for its contents. |
| **Cassette lid that latches** | `HingeRotate`, `hinge.axis = Y`, `hinge.rangeAngle = 72`, `hinge.snapMode = Ends`, `snapping.angleSnap = 9`. The script sets `lid.enabled = false` when it is closed (locked) and enables the cassette `DragTarget` only while it's open. |

## Furniture and room decoration

| Object | Settings |
|---|---|
| **Sofa / table on the floor** | `SnapToSurfacesFloor` (or `SnapToSurfaces` + `surface.mask = <floor layer>`), `xrHold = AlwaysSnap`. Mouse wheel turns it while carried (`rotation = YawOnly`, `snapping.angleSnap = 15` for detents). Turning and resizing with the mouse: `rim.edge = Rotate`, `rim.corner = ScaleProportional` (the rim sizes itself). For non-box shapes or meshes with holes add `grab.boundsRaycast = true`; for side views `rim.mode = FaceGrid`. |
| **Furniture that must not overlap** | add `checkForCollider = DestinationOnly` (resolve on release) or `DestinationOnlyStrict` (no overlapping pose ever). Colliders on all furniture. |
| **Chair turned by a ring handle** | Chair: `SnapToSurfaces`, floor `surface.mask`. Child ring mesh: `HingeRotate`, `hinge.axis = Y`, `hinge.rangeAngle = -360`, `customTransform = chair`. The ring turns the chair, the body moves it. |
| **Picture on a wall** | `XYPlane`, `limitArea = <box on the wall, sibling of the pictures>`, `rotation = Locked`, `checkForCollider = PathAndDestination` (pictures don't overlap), `xrHold = AlwaysSnap`. |
| **Rug / decal flat on the floor** | `SnapToSurfacesFloor`, `surface.offset = 0.002` (small gap along the normal, no z-fighting), `rotation = YawOnly`. |
| **Wall lamp on one specific wall** | `SnapToSurfaces` (or `SnapToSurfacesWalls`), `surface.objects = [wall mesh]`, `surface.anchor = Pivot` (or `Custom` + `surface.customAnchor` = the back plate), `surface.alignToNormal`, `rotation = Locked`. `dragStarted`/`dragEnded` toggle a wall highlight object. |
| **Floor-only / wall-only / ceiling-only** | `SnapToSurfacesFloor` / `SnapToSurfacesWalls` / `SnapToSurfacesCeiling` + `surface.alignToNormal`; `surface.orientationTolerance` (default 30°, max 45°) sets how far a face may tilt. Pointing at a wrong face holds the object where it last had a surface, and outlines it on the refused face. For other rules, add a code `surface.normalFilter`. The rule only sees surfaces the drag moves onto, so if an object can *start* on a refused face, also veto that release with `allowDrop`. |
| **Small props** (candle holders) | `SnapToSurfaces`, `surface.alignToNormal`, `ignorePhysicsWhileDragging`, `Rigidbody` (falls once released). |
| **Spawn copies from a stack** | `Duplicatable` (engine) on the source + `DragControls` on the object: the press makes a clone and drags it. Used for bricks, vegetables, trees. `limitCount` caps clones. |

## Handles that drive another object

The grip is a child sprite or mesh with its own `DragControls` and `customTransform = <object>`.

- **Bigger grip for a slider:** an info icon next to the slider handle with the same `Slide` settings and `customTransform = <slider handle>`. Both drive the same handle and both fire `valueChanged`.
- **Rotation icon that swipes:** `HingeRotate`, `hinge.axis = Y`, `hinge.rangeAngle = -360`, `customTransform = <rotating object>`, `hinge.input = Swipe` (sideways movement, works at any view angle; `Circular` stops working when the axis is seen edge-on).
- **Move + "scale & turn" icon on a tree:** tree: `XZPlane`. Child icon: `ScaleAndRotate`, `hinge.axis = Y`, `hinge.rangeAngle = -360`, `customTransform = tree`. As a child, the icon grows with the tree. To keep its size, store `icon.worldScale` in `start` and write it back in `onBeforeRender`.
- **Rug resized from each edge:** see the next section.

## Resizing

| Object | Settings |
|---|---|
| **Uniform resize of a crate** | `Scale` with defaults (`scaling.mask = (1,1,1)`, `scaling.min 0.25`, `scaling.max 4` in Unity). |
| **Rug stretched from one edge (one component)** | On the rug: `XZPlane`, `rim.edge = Stretch`, `rim.corner = ScaleFree`, `scaling.mask = (1,0,1)`, `scaling.min`/`scaling.max`, `limitArea`. The middle moves it; an edge stretches that axis with the opposite edge fixed; a corner resizes both. |
| **Rug stretched from one edge (visible handles)** | Four edge handles in a `Handles` group that is a **sibling** of the rug (not a child, so they don't inherit its scale). Each: `Scale`, `customTransform = rug`, `customPivot = <empty on the opposite edge>` (child of the rug), `scaling.mask = (1,0,0)` or `(0,0,1)`. Keep each handle on its edge with a small script: each frame, read `getBoundingBox(rug)` and set the handle's `worldPosition` to the middle of its side, plus a small margin. Moving the rug: a `DragControls` on the rug mesh, `XZPlane`, `customTransform = rug root`, `limitArea`. |
| **Picture resize corner** | child icon: `Scale`, `customTransform = picture`, `scaling.mask = (1,0,1)`, `scaling.max = 2`, `checkForCollider = DestinationOnly`. |
| **Squash-and-stretch balloon** (keeps volume) | handle: `Scale`, `customTransform = balloon`, `customPivot = <far end>`, `scaling.mask = (-0.5,-0.5,1)`. Mask entries are **exponents**: stretching Z by `s` scales X and Y by `s^-0.5`. `returning.mode = Rest` springs back. |

## Rotation-only objects

| Object | Settings |
|---|---|
| **Joystick** | `Rotate`, `rotate.x` and `rotate.y` each `startAngle = ±25`, `rangeAngle = ∓50`, `engageThreshold = 8`; `rotate.z.enabled = false`. `returning.mode = Rest` with an overshoot `returning.curve` (springs to the centre). `applyAngularVelocityOnRelease = false`. Read `normalizedAngles` (copy it, it's a live buffer). |
| **Trackball you can flick** | `Rotate`, all three axes free (`rangeAngle = 360`), `Rigidbody` with `useGravity = false` and frozen position. A flick keeps it spinning. |
| **Globe on its axis** | `Rotate`, only `rotate.z` enabled, free. `Rigidbody` with frozen position and the two other rotation axes. |
| **Cannon / turret** | platform: `HingeRotate`, `hinge.axis = Y`, free. Barrel (child): `HingeRotate` with a limited pitch range (`hinge.startAngle = -14`, `hinge.rangeAngle = 41`). |
| **Robot arm** | a chain of `HingeRotate` joints, each a child of the previous one, each with its own `hinge.axis` and range (`J1 Y ±170°`, shoulder `Z startAngle 123 rangeAngle -182`, …). An IK handle (`Attached`, `rotation = Free`) is solved by a script that reads `getRestPose()` per joint and pauses while a joint is grabbed (`dragStarted` / `dragEnded`). |

## Containers and carrying contents

| Setup | Settings |
|---|---|
| **Box you drop things into** | `DragTarget` `mode = Area`, `area.region = <child box marking the inside>`, `area.fit = AutoFit`, `snapping.whenPointedAt`, `holding.parentOnDrop`. Objects: any moving mode (`SnapToSurfaces` + `surface.alignToNormal` works well). |
| **Cooking pot** (carry it with its contents) | on the pot: `DragControls` `SnapToSurfaces`, `rotation = Free` **and** `DragTarget` Area, `area.fit = AutoFit`, `holding.parentOnDrop`, `holding.areaOccupants`, `filter.mask = <vegetables layer>`. |
| **Pan / pot grabbed by its handle** | `SnapToSurfaces`, `grab.mode = Custom`, `grab.points = [handle empties]` (each empty's scaled unit cube is the grab area), `surface.anchor = Pivot`, `surface.alignToNormal`, `ignorePhysicsWhileDragging`. |
| **Shelf with places for pots** | `DragTarget` `Slots`, `slots = [5 empties]`, `snapping.whenPointedAt`, `snapping.rotation = false`, `holding.parentOnDrop`, `filter.mask = <pots layer>`. Stove top: same with 4 slots and `snapping.distance = 0.05`. |
| **Glass with a lid and fruit inside** | glass: `DragTarget` `Slots` with one lid slot, `filter.objects = [lid]`, `filter.blockUnallowed = false` (fruit can be aimed *through* it). Inner child: `DragTarget` Area, `area.capacity = 6`, `area.dropPoint = OnTop`, `holding.adoptChildren = false`. Lid: `Attached`, `attachedDepthRaycast`. |
| **Fruit bowl** | `DragTarget` Area, `area.dropPoint = ThroughTop`, `holding.parentOnDrop`. Fruit: `Rigidbody` + `ignorePhysicsWhileDragging`, `rotation = Free`. |
| **Balance scale** | two pans, each `DragTarget` Area, `area.capacity = 3`, `snapping.rotation = false`, `holding.parentOnDrop` (weights tilt with the beam). The script sums `pan.occupants` each frame. |
| **Quiver / arrow box** | `DragTarget` `mode = Stacked`, `slots = [2 empties]`, `stack.count = 4`, `stack.direction = (1,0,0)`, `snapping.whenPointedAt`, `holding.parentOnDrop`, `filter.mask = <arrows layer>`. Arrows: `dragTargets = Require`, `ignorePhysicsWhileDragging`, kinematic `Rigidbody`. |
| **Record crate** (pull a record out) | `DragTarget` `Slots` (5), `direction = DragTargetAxis.NegZ`, `fly.height = 0.18` (records fly in/out along the slot's -Z), `engage.threshold = 0.1` + `engage.elastic` (resists before letting go). Records: `dragTargets = Require`. Platter: `Slots` with one slot, `fly.height = 0.08`. |
| **Shelf that takes any size** | `DragTarget` `Slots` or `Area`, `holding.scaleFit = DragTargetScaleFit.ShrinkToFit`, `holding.maxSize = (0.3, 0.4, 0.3)` (world units along the slot / region axes). Oversized items shrink uniformly while held and get their size back when taken out. |
| **Rug rack that swaps** | rack: `DragTarget` `Slots` (2), `holding.dropScale = 0.38` (rugs shrink while on the rack; `scaleFit` stays at its default `DropScale`), `fly.height`, `swap.hoverDistance`. Floor spot: `DragTarget` Single, `filter.blockUnallowed = false`, `allowedObjectDragStarted` / `allowedObjectDragEnded` show and hide a marker. Rugs: `XZPlane`, `dragTargets = Require`, `dragOffset = 0.5`. Dropping on a full slot swaps (`swap.onFullSlot`, default on). |

## Board games and puzzles

| Game | Settings |
|---|---|
| **Chess** | board: `DragTarget` `Grid`, `8 × 8`, `grid.spacing = 0.0625`, `snapping.onRelease`, `holding.parentOnDrop`, `filter.objects = [32 pieces]`. Pieces (children of the board): `XZPlane`, `limitArea = <board mesh>`, `dragTargets = Require`, `dragOffset = 0.26` (lifted while carried). Rules: `allowDrop` → `e.disallow()` unless `e.currentState.dropSlot` is a legal square. A lever (`HingeRotate`, 2 steps) switches rules on and off. |
| **Jigsaw** | tray: `DragTarget` `Slots` (9), `snapping.whenPointedAt`, `fly.height = 0.2`; `beforeDrop` vetoes a tile whose name suffix doesn't match `slots[e.slot]`. Storage: `DragTarget` Area with `snapping.onRelease`. Tiles: `SnapToSurfaces`, `dragTargets = Require`. |
| **Shape sorter** | one `DragTarget` Single per hole, `filter.objects = [its shape]`, `snapping.distance = 0.09`, `snapping.onRelease`, `fly.height = 0.15`. Shapes: `SnapToSurfaces`, `dragTargets = Require`. On `objectDropped` the script calls `hole.releaseObject(shape)` and sinks it. |
| **Sliding-block parking puzzle (colliders)** | every block: `Slide` along its row/column (`slide.axis` X or Z, range in cells, `slide.snap = 1`), `checkForCollider = PathAndDestinationStrict`, `BoxCollider`. Blocks stop at each other; no script. |
| **Same puzzle on a grid** | board: `DragTarget` `Grid 6 × 6`, `snapping.rotation = false`, `swap.onFullSlot = false`, `holding.parentOnDrop`. Blocks: `XZPlane`, `dragTargets = Require`, `snapping.points = [one empty per cell the block covers]`, `rotation = Locked`. |
| **Seed bed** | `DragTarget` `Slots` (8), `fly.height = 0.09`, `engage.threshold = 0.18` + `engage.elastic`. `allowTarget` refuses anything that isn't a spawned seed. A planted seed is locked with `dc.dragMode = DragMode.None`; grown carrots get a `DragControls` (`engage.planeThreshold = 0.18`, elastic) and `allowDrop` refuses releases over the bed. |

## Snapping parts together

**Building bricks** (each brick receives and plugs in):
```ts
import { DragAxis, DragCollisionCheck, DragControls, DragMode, DragTarget, DragTargetMode, DropTargetMode } from "@needle-tools/engine";

const dc = brick.addComponent(DragControls);
dc.dragMode = DragMode.SnapToSurfaces;
dc.dragTargets = DropTargetMode.Allow;      // default Disallow ignores targets
dc.snapping.points = bottomSockets;          // empties under the brick ("Slot.*")
dc.checkForCollider = DragCollisionCheck.DestinationOnly;
dc.ignorePhysicsWhileDragging = true;

const dt = brick.addComponent(DragTarget);
dt.mode = DragTargetMode.Slots;
dt.slots = topStuds;                    // empties on top ("Stud.*")
dt.snapping.distance = 0.03;
dt.snapping.whenPointedAt = true;
dt.snapping.checkForCollider = true;             // landing space must be free
dt.snapping.rotationSteps = 4; dt.snapping.rotationAxis = DragAxis.Z;  // fits 4 ways around the stud axis
dt.snapping.autoRotate = true;                   // cycles orientations while hovering
dt.swap.onFullSlot = false;
dt.holding.parentOnDrop = true;                 // the stack moves as one
dt.filter.mask = bricksLayerMask;
```
A `snapping.points` entry mates with a slot, so a 2×4 brick can land on any stud with any of its sockets. Bricks also have a non-kinematic `Rigidbody` + `BoxCollider` and `Duplicatable` on the spawn copies.

**Stackable crates:** each crate `SnapToSurfaces` + `surface.alignToNormal`, and `DragTarget` `Slots` with one empty on its top, `snapping.distance = 0.22`, `snapping.whenPointedAt`, `holding.parentOnDrop`, `swap.onFullSlot = false`, `filter.mask = <crates layer>`.

**Sword in a stone:** `Attached`, `attachedDepthRaycast`, `engage.planeThreshold = 0.45`, `engage.elastic`, `engage.stiffness = 0.47`. It stretches toward the hand and only comes free past 0.45 units.

## Machines

A machine is a few `DragControls`/`DragTarget` components plus one script that reads them. The script holds references (`@serializable(DragControls)`, `@serializable(DragTarget)`) and only reads values or listens to events. It never does its own raycasting.

| Machine | Parts |
|---|---|
| **Cassette player** | 9 controls (buttons `Slide` + return, switches `Slide` + `Steps`, volume/tune `HingeRotate`, lid `HingeRotate`). A `DragTarget` `Slots` for the tape with `filter.tags = ["Cassette"]`, `direction = DragTargetAxis.PosZ`, disabled until the lid opens. The tape: `Attached`. The script reads `normalizedValue` every frame. |
| **Stove + oven** | 5 dials (6-step hinge), oven door, rack, stove-top `Slots`. The script maps each dial's `normalizedValue` to a plate glow and cooks whatever `plates.getOccupant(slot)` holds. |
| **Ballista** | base `HingeRotate` Y (aim). Arm `HingeRotate` (pitch) + `DragTarget` `Slots` with the arrow slot, `direction = DragTargetAxis.NegY`, `fly.height = 0.92`, `filter.mask`. Draw string: `Slide`, `slide.axis = Z`, `slide.max = 0.53`, `returning.mode = Rest`, `returning.duration = 0.3`, overshoot `returning.curve`. On `dragEnded`: read `normalizedValue` (before the return resets it), `loadTarget.releaseObject(arrow)`, wait one frame, then apply the impulse. |
| **Cannon** | barrel `HingeRotate` + `DragTarget` (cannonballs in `filter.objects`); `objectDropped` triggers the fire animation. |
| **Juice mixer** | button `Slide` (`slide.max = -0.01`, return). Mixes when the inner Area is full (`occupants.length >= area.capacity`) and the lid slot is occupied, then `releaseObject` + destroy each fruit. |

## Script glue

The calls a game-logic script needs. Everything else is component settings.

```ts
// Values (in-place modes)
dc.normalizedValue;                         // 0…1 across the range — buttons, dials, switches, string draw
dc.currentValue;                            // units / degrees from rest
dc.normalizedAngles;                        // Rotate: Vector3 0…1 per axis (live buffer)
dc.valueChangedNormalized.addEventListener(v => light.intensity = v * 5);

// Drag lifecycle
dc.dragStarted.addEventListener(e => {});  // pause IK, show highlights for legal squares
dc.dragEnded.addEventListener(e => { if (e.returning) return; /* harvest, fire */ });
dc.allowDrag.addEventListener(e => {       // once per press, before anything moves
  if (!myTurn(e.object)) e.disallow();
});
dc.allowDrop.addEventListener(e => {       // every frame + once on release
  const s = e.currentState;
  if (s.dropTarget !== board || !legal.has(s.dropSlot)) e.disallow();
});
dc.currentState != null;                    // "being dragged right now" (hover/drag highlight)
dc.enabled = false;                         // lock a control (latched lid, planted seed)
dc.dragMode = DragMode.None;                // same, but keeps the component active
dc.getRestPose();                           // authored pose that ranges are measured from
dc.setNormalizedValue(1);                   // open a drawer or lid from code (Slide / HingeRotate)

// Targets
dt.occupants;                               // live array — copy before mutating: [...dt.occupants]
dt.getOccupant(slot);                       // what's in a slot (the hovered one is dc.currentState.dropSlot)
dt.objectDropped.addEventListener(e => e.object /* , e.slot */);
dt.objectRemoved.addEventListener(e => e.reason /* DraggedOut, Swapped, Released, Destroyed */);
dt.allowTarget.addEventListener(e => { if (!ok(e.object)) e.disallow(); });   // once per drag
dt.beforeDrop.addEventListener(e => { if (!fits(e.object, dt.slots[e.slot])) e.disallow(); });
dt.allowedObjectDragStarted.addEventListener(e => marker.visible = true);    // light up valid targets
dt.releaseObject(obj);                      // take it out before you fly, sink or destroy it
dt.enabled = open;                          // a slot that only accepts while a lid is open

// Spawn-and-drag in one press (seed pouch, Duplicatable does the same)
onPointerDown(args: PointerEventData) {
  const clone = instantiate(template, { position: args.point, keepWorldPosition: true, visible: true });
  clone.getComponent(DragControls)?.onPointerDown(args);   // forward onPointerUp the same way
}
```

## Pitfalls

- **Impulses on release get overwritten.** `DragControls` writes its own release velocity onto the dragged rigidbodies *after* `dragEnded`. Call `releaseObject` first, then `await delayForFrames(1)`, then apply the force.
- **`resetToRest` / `returning.mode` resets `normalizedValue`.** Read the value at the start of `dragEnded`.
- **Seated objects can't be turned or resized.** While an object sits in a `DragTarget` (and during the drag that lifts it out), rotation, pinch scale and edge/corner grabs are off. The lock lasts the whole drag that lifts a piece out, so to turn it, drop it outside the target and drag it again, or turn it from a script. A target's own `snapping.rotationSteps` / `autoRotate` still turn it.
- **Hinges and knobs track joints between drags.** `currentValue` / `normalizedValue` follow a lid a `HingeJoint` swings shut, but no `valueChanged` fires for it. A machine that must react then should poll `normalizedValue` each frame (as the cassette player does).
- **A target may parent objects to a helper child.** With `holding.parentOnDrop` on an unevenly scaled transform, held objects go under an auto-created child, not the target itself. Use `dt.occupants` to find what it holds.
- **Handles parented to the object they resize grow with it.** Put them in a sibling group and set their positions from the target's bounds (`getBoundingBox`) every frame.
- **`limitArea` must not be a child of the dragged object.** Chess pieces are children of the board target and use the board *mesh* (a sibling) as `limitArea`.
- **Settings that do nothing on their own:**
  - `surface.customAnchor` without `surface.anchor = Custom`.
  - `rim.mode` without `rim.edge` / `rim.corner`.
  - `snapping.gridSpace = Local` without `snapping.gridResolution > 0`.
  - `snapping.distance` on `Area` targets.
- **A container target blocks aiming at what's inside it.** Set `filter.blockUnallowed = false` on the outer target (a glass with fruit inside, a floor marker under furniture).
- **Names lose their dots at runtime.** `PuzzleTile.006` arrives as `PuzzleTile006`; match name suffixes with `/\.?(\d{3})$/`.
- **`occupants` and event args are reused buffers.** Spread them before iterating while you release or destroy.
