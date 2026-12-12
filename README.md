# GUN LAB — M4 viewmodel range

A first-person M4 rifle test scene: your FBX model (M4 + skinned arms) on a gray range floor with targets to shoot.

**Play:** open `index.html` (needs internet once for the three.js CDN; model + textures load from this repo).

**Controls**

- WASD move · SHIFT sprint
- Click to lock mouse · LMB fire (full-auto 780 rpm) · RMB aim down sights
- R reload · M sound on/off · ESC release mouse

**What's in it**

- M4 viewmodel with gloved hands, rendered in a separate overlay pass (never clips through walls)
- ADS with real iron-sight alignment + tritium front dot, FOV zoom, reduced sensitivity
- Full-auto fire, recoil springs (viewmodel + camera kick), bolt/trigger animation
- Staged reload: gun dips, mag drops (physical mag falls to the floor), fresh mag in, bolt release
- Walk/sprint bob, look sway, shells ejecting with floor bounce, tracers, sparks, decals
- Muzzle flash with gradient sprites + point light that lights the gun and the world
- 3 silhouette targets: head = 100 dmg, torso = 34, fall over, auto-respawn
- HUD: ammo, fire mode, shots/hits/kills/accuracy; hitmarkers + damage numbers
- Synth audio for fire, dry fire, reload clicks, hitmarker, target fall
