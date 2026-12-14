# Bellglass Arcade

Build a single-player, 3D Unity physics puzzle for Android and the web. The player flicks a marble into a clockwork display and tries to ring every brass bell before the marbles run out. The best shot might strike a bell directly, bank off a brass rail, or break a glass foot so a whole shelf tips and rings three bells in sequence.

The reference is *Smash Fest: Break and Blast*. Keep its quick aim, short rounds and pleasure of watching a stack collapse. Give Bellglass its own identity through playable musical instruments, hand-built clockwork sets and puzzles with several ways through them. [Play the VIVERSE reference](https://www.viverse.com/VmXn9v8)

## What a shot should feel like

- **Aim and release.** Drag anywhere on the playfield to angle the launcher and pull back for power. A short dotted arc shows the opening trajectory and leaves the bounce for the player to work out. Use the same gesture with a mouse. Sliding back to the launcher cancels the shot.
- **Make materials behave differently.** A marble glances off a curved brass rail. A ceramic foot cracks and drops the shelf it supports. A glass pane bursts into bright slivers. A heavy clock weight swings on its pivot and keeps enough momentum to strike the bell behind it.
- **Let the last marble count.** If the final shot sets a pendulum swinging, keep the camera on it until the chain reaction settles. Each bell plays its own note and lifts a small flag. Ringing the last bell completes the stage with a chord built from those notes.
- **Keep replay immediate.** One tap resets the display. Award up to three stars per run. Ring every bell to earn one, then add a star for finishing at or below par and another for hitting the optional silver chime. Show the player which star they can still improve.

## Campaign and gallery

Build 24 authored stages across four districts, six per district. Give each district a recognizable silhouette, palette and puzzle idea.

| District | Look | What the player discovers |
| --- | --- | --- |
| Porcelain Lane | Cream shopfronts, cobalt-painted tiles, apricot morning light | Break a support to tip a shelf. The first display lets one falling cup ring two bells. |
| Copper Conservatory | Greenhouse arches, oxidized copper, leaf shadows | Bank marbles around hanging plants. A curved rail offers a shortcut to the silver chime. |
| Lantern Market | Indigo dusk, vermilion awnings, pools of warm lantern light | Release pendulums and time shots through moving shutters. Read the rhythm from the swinging lanterns. |
| Midnight Belfry | Moonlit slate, backlit clock faces, gold bell rims | Combine banks, drops and swings. The finale is a playable clock tower that strikes midnight as it collapses. |

Make the level gallery feel like a clockmaker’s display cabinet. Give each card an image of its actual starting layout, its stars and the player’s best shot count. Finishing a district restores a miniature music box in the cabinet. Tap it to hear that district’s melody again.

## Graphics, sound and performance

Use a fixed three-quarter camera, beveled silhouettes and painted detail that holds up on a phone. Give porcelain a thin moving highlight as it rolls, brushed brass a broad warm reflection, and broken glass a pale edge against the dark set. Keep scenery behind the playfield lower in contrast so players can spot the supports and read a possible shot.

Make the impact readable in order. First show the point of contact, then the break, then the falling structure. Give each material its own sound and debris shape. Pan the bell notes across the stereo field as the chain travels. Keep screen shake subtle and optional. The raised bell flag and star shapes should also communicate progress with the sound off.

Design for 60 FPS on the standard graphics setting. In Unity’s Universal Render Pipeline, bake the set lighting, use reflection probes for metal, and give moving puzzle pieces contact shadows. Spend physics on pieces that can change the shot. Reuse decorative shards, sparks and dust from pools. The lighter graphics setting should reduce render scale, shadow resolution and decorative fragments while preserving every playable collision and bell.

## Full-stack player features

- **Guest play and cloud saves.** Open straight into the first puzzle as a guest. Save clears on the device immediately. Linking an account carries the campaign, best clears and music-box collection between the Android APK and browser game. When an offline device reconnects, keep the highest star total and the lowest winning shot count for each stage independently.
- **Level library and content database.** Give each stage a stable ID. Store its layout, shot allowance, par, bell notes, gallery art and district order together. Keep player records tied to that ID so a renamed stage retains its history. A creator dashboard lets a designer arrange stages, update a gallery card and publish a district.
- **One campaign across both editions.** Android runs as a landscape APK with touch controls and offline access to downloaded districts. The web edition opens from a browser link, supports mouse and touch, and loads the first puzzle before downloading later districts. Both use the same levels, scoring rules and gallery.
