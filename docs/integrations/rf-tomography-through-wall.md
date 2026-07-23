# RF tomography through-wall demo

[`rf-tomography-through-wall-demo.html`](./rf-tomography-through-wall-demo.html) is a self-contained, phone-friendly page demonstrating the coarse RF tomography tier (ADR-030 Tier 2) that reconstructs occupancy through walls from WiFi link attenuation. It ports `RfTomographer` — the DDA ray-marching link-weight computation and ISTA L1 solver — line-for-line from `v2/crates/wifi-densepose-signal/src/ruvsense/tomography.rs` into browser JS, verified against the same behavior as the Rust unit tests (zero attenuation → zero occupied voxels; non-zero attenuation → non-zero density).

## What it shows

A two-room floorplan with a dividing wall (and doorway gap) and 8 simulated WiFi nodes around the perimeter (28 undirected links). Drag the pink ring (ground truth, shown only for verification) and watch the real solver reconstruct an occupancy heatmap from synthetic per-link attenuation — including when the person is in the other room, behind the wall, because WiFi already passes through drywall at only a few dB of loss. That's the actual physical basis for "through-wall" sensing: no camera is involved, so a wall that blocks light doesn't block a 2.4/5 GHz link.

A **baseline calibration** toggle demonstrates why [ADR-135's empty-room baseline](../adr/ADR-135-empty-room-baseline-calibration.md) exists: the static wall loss is present whether or not anyone is home, so it has to be subtracted (from an empty-room baseline reading) before the solver runs, or it gets reconstructed as a spurious stripe of "occupancy" along the wall itself. With calibration on, the reconstructed peak lands within ~0.3–0.7 m of the true position (limited by voxel resolution); with it off, the occupied-voxel count roughly triples and smears along the wall.

## Honest scope

This is the **coarse occupancy tier** — a low-resolution blob (~0.4 m voxels), the same resolution ADR-030 documents for Tier 2. It is not a body silhouette. A crisp full-body outline requires a different, far less validated research track (17-keypoint pose from paired camera+CSI training — see `examples/through-wall/wiflow_browser.html`), where this project's own honestly-reported numbers are modest: 82.3% held-out presence-detection accuracy (after retracting an earlier "100%" claim) and limited camera-free pose accuracy. All attenuation data in the demo is synthetic (simulated body-attenuation model + configurable sensor noise) — there is no live CSI hardware behind it.
