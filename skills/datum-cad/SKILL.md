---
name: datum-cad
description: Make a STEP or STL file of a mechanical part or assembly, with a parts list of what to make and what to buy. Use when the user wants a real CAD file to 3D print, machine or import (bracket, mount, plate, spacer, enclosure, holder, fixture, adapter), or asks for a buildable design with hardware.
---

# Datum CAD

Datum turns a description into a CAD model, checks the geometry and returns STEP and STL files. No account or key.

## Steps

1. Call `datum_create_design` with the part, its sizes, material and anything it mounts to.
2. Call `datum_get_design` with the returned id until `ready_to_use` is true.
3. Give the person `page_url`, `step_url`, `stl_url` and the parts list.

A single part usually takes a few minutes. Tell the person it is building.
