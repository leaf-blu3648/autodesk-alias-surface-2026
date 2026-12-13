<h1 align="center">Autodesk Alias Surface 2026 - NURBS Class-A Surfacing CAD for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-7c3aed?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><i>Autodesk Alias Surface 2026 - NURBS modeling, Class-A surfacing, design visualization</i></p>

<p align="center"><img src="./assets/cover.png" alt="Autodesk Alias Surface 2026 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 Windows Installer</h2>

<p align="center">
  <a href="https://leaf-blu3648.github.io/autodesk-alias-surface-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## In 60 seconds

* A 3D surface modeling program for Windows built around NURBS and Class-A surfacing tools.
* Day one: open a sample model, sculpt control vertices with Surface Edit, inspect continuity with Curve Curvature.
* After Finish, the surface is trimmed and stitched, ready to export as an IGES or STEP file.

## First 3 clicks
​
1. Click File > Open and choose a sample .wire file from the Samples folder to load geometry.
2. Click the Surface Edit tool, then drag the CV handles to pull the hull into shape.
3. Press F5 (or click Render > Hardware Render) to preview the surface with materials applied.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New wire file |
| Ctrl+O | Open an existing model |
| Ctrl+S | Save the current wire file |
| Ctrl+Z | Undo the last modeling action |
| Shift+S | Open the Surface Edit tool |
| Ctrl+H | Toggle the control vertex hull display |
| F5 | Hardware render the current view |
| A | Frame all objects in the viewport |
| Alt+C | Open the Curve Curvature comb tool |
| Spacebar | Open the marking menu at the cursor |

## Next steps

* **Layers and symmetry** - Set up a mirror plane so both halves of the surface update as you model.
* **Continuity analysis** - Run a curvature check across stitched patches to confirm G2 transitions.
* **Export presets** - Save an IGES or STEP export preset tuned for your downstream CAD tool.

## FAQ
​
### How does Alias Surface differ from Alias AutoStudio?
Surface ships the surfacing and visualization toolset, while AutoStudio adds concept sketching, subdivision, and animation workflows. Surface is aimed at modelers who only need Class-A patch work.

### Can I open files from older Alias versions?
Yes, the 2026 release reads wire files back several versions. Save a copy before opening older files if you plan to keep the original layout intact.

### Does the viewport use GPU acceleration?
Hardware rendering and diagnostic shading run on the graphics card. Keep a current GPU driver installed so the diagnostic shaders and curvature displays render correctly.

## Notes

Autodesk and Alias are trademarks of Autodesk, Inc. This page is an independent quick-start reference and is not affiliated with or endorsed by Autodesk. Feature names and shortcuts may change between releases.

<!-- m:48b30c153d -->
