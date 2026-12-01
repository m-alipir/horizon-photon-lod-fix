# Photon LOD transition fix for Horizon

This patch carries the terrain handover fade through Horizon’s shader-pack pipeline. The Photon shader pack itself is distributed separately. The patch is source only.

Base Horizon revision: [2b77287de099c9316278ba7ac4d83590fdb7ef30](https://github.com/horizon-rust/horizon/tree/2b77287de099c9316278ba7ac4d83590fdb7ef30). In a checkout of that revision, run `git apply --check /path/to/photon-lod.patch`, then `git apply /path/to/photon-lod.patch` and rebuild Horizon using its build instructions.

The original combined build passed 112 GPU fixture cases on Vulkan and an RX 9070. The isolated patch was checked for applicability. It has not been rebuilt or visually retested independently. This patch covers the terrain handover only.

Horizon source changes are licensed under LGPL-3.0-or-later. See LICENSE and GPL-3.0.txt.
