# Hand asset

The continuous, skinned right-hand mesh is from the official WebXR Input Profiles assets package.

- Upstream: https://github.com/immersive-web/webxr-input-profiles
- Revision: f4992299601614adbfefd398dc8e281556bb7444
- Original: packages/assets/profiles/generic-hand/right.glb
- Source: https://raw.githubusercontent.com/immersive-web/webxr-input-profiles/f4992299601614adbfefd398dc8e281556bb7444/packages/assets/profiles/generic-hand/right.glb
- License: MIT, Copyright (c) 2019 Amazon. The complete package license is in WEBXR-HAND-LICENSE.md.
- File: hand-right.glb, 94,004 bytes
- SHA-256: 291790c14f7f88a7f9bd35330c47392ed8e8d395ae6728f4bb7089f1bc1f2b96

The downloaded GLB is unchanged. The game poses its existing joints around the bottle and replaces its neutral material at runtime. Because the grip is fixed relative to the bottle, the posed mesh is baked once and receives one Loop subdivision pass with smooth normals; this avoids visible low-poly finger edges without per-frame skinning work. Nail plates, deterministic micro-surface detail, and the wrist/forearm extension are generated in src/three/holding-hand.ts. No remote asset request, camera permission, XR device, or hand-tracking data is used during play.
