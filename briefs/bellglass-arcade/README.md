# Bellglass Arcade

Build a portrait Unity arcade game for Android and the web. The player looks down a sunny beach over the barrel of a blue carnival cannon. Ahead, a stack of painted cans and star-stamped blocks balances on a striped platform. Tap a bottom corner, send a glossy ball through the support, and watch the top rows lean, slide and tumble into the sand. Clear the platforms before the balls run out.

## The three references

| Reference | What to bring into the game |
| --- | --- |
| Royal Stack gameplay | Use this for the playable view. The blue cannon enters from bottom center, the stack faces the player squarely, and clear sand separates them. Keep the balls counter at top left and the settings button at top right. [Single-platform gameplay](https://play-lh.googleusercontent.com/p9ldMLTxJ_rPTBYzTgqrlqIHPQsgDAWpPp0AJm7r4RKLJb_0awnk-WuxfhfDNeaS9z1LyYN0CQ3-a-zEe47WDw=w1052-h592) · [Twin-platform gameplay](https://play-lh.googleusercontent.com/ed4DplcOLYIp8QoeFA1bg_qk0UYUs1TD42omtQmpP09RSDwQ_n4riVYrdwm_XOjHhpS5LSTknyY5_lOEu9iX=w1052-h592) |
| Royal Stack cover | Bring the cover's richness into the playable scene. Give the barrel deep blue enamel and polished gold rings. Let sunlight catch the rounded edges of blocks, and let the ball's highlight move as it spins. [Cover art](https://play-lh.googleusercontent.com/MWubXpKiXeY4JPPD35gFb-A-RiYaLplWAtgtazydEC57iQoQRf-E4d0nHdXucVMBvj9LhkIi1QC-wnQd6c0QHA=w1052-h592) |
| Smash Fest: Break and Blast | Use its fairground energy and physics-puzzle rhythm. A shot takes an instant, but the fun is seeing how far one well-placed hit travels through a stack. Work colorful tin targets, bunting and celebratory sound into the beach setting. [VIVERSE game](https://www.viverse.com/VmXn9v8) |

## What the player sees

- **Camera and depth.** Frame the game vertically in 9:16. Crop the near end of the cannon at the bottom edge so the player sees along its barrel. Show a little of the platform top and the sides of the cans so their depth is readable. Keep the whole stack in frame. On a wide browser, extend the beach at the sides and keep the same central aiming view.
- **Beach and light.** Use sunlit golden sand in the foreground, palms and a pennant arch in the middle distance, then turquoise water, small sailboats and a clear horizon. A shell beside the cannon can cast a crisp shadow. Distant huts and clouds should be softer. Leave open sand immediately behind the targets so the first falling piece is easy to see.
- **Cannon and targets.** Give the cannon a flared muzzle, lacquered cobalt body and warm gold trim. Build the targets as chunky 3D objects. Tin cans have rolled silver rims and painted bands. Wooden blocks have rounded corners and recessed stars. Use a broad highlight on enamel, a narrow glint on metal and a matte finish on sand. Model original props and paint original markings for the game.
- **HUD.** Show a large white ball count inside a rounded blue-and-gold badge. The opening wall starts at 20 balls. Keep settings accessible by thumb and leave the center of the screen clear during a shot.

## Shooting and levels

Tap or click a point on the stack to aim and fire. The cannon tilts toward that point, kicks back once and returns to rest. On impact, a tin can rings and skids on its rim, a wooden block lands with a thud, and a loose ball can roll into the next column. Use a short trail to make a fast shot visible. Keep the camera steady through the collapse. On the final ball, let moving targets settle before scoring the round.

Build 24 handcrafted levels in the same seaside fairground. Change the puzzle silhouette and the best place to hit it as the campaign progresses.

| Levels | Target layouts and shot ideas |
| --- | --- |
| 1–6 | Start with a square wall of orange star blocks, then introduce low can pyramids. Make the difference between a center hit and a corner hit visible within the first two shots. |
| 7–12 | Stack silver-and-red cans on wooden bases. Add cone caps, narrow towers and stepped pyramids. Removing one wooden foot can send several cans over the edge. |
| 13–18 | Build arches with long crosspieces and gaps between supports. A side hit can rotate a beam and sweep the neighboring stack off its platform. |
| 19–24 | Use two pedestals, offset towers and mixed-material bridges. In the finale, the player can topple a tall central column across the gap to clear the far platform. |

Award a clear when every marked target is off its platform. Give one star for a clear, a second for meeting the level's shot par and a third for beating par. Let the player retry in one tap or go straight to the next stack.

## Gallery, saves and graphics settings

- **Level gallery.** Show each level's actual opening stack on its card, alongside stars and best shot count. A player should recognize the twin towers or the stepped pyramid from its thumbnail. Unlock the next card on a clear.
- **Guest play and cloud progress.** Start immediately as a guest and save each clear on the device. A linked account shares unlocked levels, highest stars and best shot counts between APK and web. Android can play downloaded levels offline and sync later.
- **Level database.** Store each layout, target materials, ball allowance, par and gallery thumbnail under a stable level ID. A creator dashboard lets a designer adjust a stack, reorder levels and publish new beach challenges to both editions.
- **Graphics options.** Aim for 60 FPS with Unity's Universal Render Pipeline. Bake beach lighting, use reflection probes for the glossy props and keep moving shadows under the targets. On lighter settings, scale down distant shadows, decorative particles and render resolution. Preserve the camera, collision shapes and shot behavior across both quality settings.
