# 3D-Printable Functional Parts

Six mechanical parts designed from scratch in **Autodesk Fusion 360** for FDM 3D printing.
Each part comes as a print-ready **STL**, a neutral **STEP** file for any CAD program, and the editable **Fusion 360 (.f3d)** source.

<p align="center"><img src="images/nema17-motor-bracket.jpg" width="49%" alt="NEMA 17 motor bracket"> <img src="images/2020-corner-bracket.jpg" width="49%" alt="2020 corner bracket"></p>
<p align="center"><img src="images/shaft-coupler-5-8mm.jpg" width="32%" alt="Shaft coupler"> <img src="images/wall-hook.jpg" width="32%" alt="Wall hook"> <img src="images/cable-clip-8mm.jpg" width="32%" alt="Cable clip"></p>

## Parts

| Part | What it does | Size (mm) | Files |
|---|---|---|---|
| [NEMA 17 motor bracket](nema17-motor-bracket) | L-bracket for a NEMA 17 stepper: 23 mm pilot bore, 31 mm M3 hole pattern, M5 adjustment slots, two stiffening ribs | 60 × 55 × 50 | [STL](nema17-motor-bracket/NEMA17_Motor_Bracket.stl) · [STEP](nema17-motor-bracket/NEMA17_Motor_Bracket.step) · [F3D](nema17-motor-bracket/NEMA17_Motor_Bracket.f3d) |
| [2020 corner bracket](2020-corner-bracket) | 90° bracket for 20 × 20 mm aluminium extrusion, with a gusset | 40 × 40 × 20 | [STL](2020-corner-bracket/2020_Corner_Bracket.stl) · [STEP](2020-corner-bracket/2020_Corner_Bracket.step) · [F3D](2020-corner-bracket/2020_Corner_Bracket.f3d) |
| [25 mm pipe saddle clamp](pipe-saddle-clamp-25mm) | Holds 25 mm pipe or conduit against a wall or panel, two screw tabs | 64 × 28 × 15 | [STL](pipe-saddle-clamp-25mm/Pipe_Saddle_Clamp_25mm.stl) · [STEP](pipe-saddle-clamp-25mm/Pipe_Saddle_Clamp_25mm.step) · [F3D](pipe-saddle-clamp-25mm/Pipe_Saddle_Clamp_25mm.f3d) |
| [5 to 8 mm shaft coupler](shaft-coupler-5-8mm) | Joins a 5 mm motor shaft to an 8 mm lead screw, with set-screw holes | 25 × 20 × 20 | [STL](shaft-coupler-5-8mm/Shaft_Coupler_5-8mm.stl) · [STEP](shaft-coupler-5-8mm/Shaft_Coupler_5-8mm.step) · [F3D](shaft-coupler-5-8mm/Shaft_Coupler_5-8mm.f3d) |
| [Wall hook](wall-hook) | Two-screw wall hook with a raised lip | 60 × 32 × 20 | [STL](wall-hook/Wall_Hook.stl) · [STEP](wall-hook/Wall_Hook.step) · [F3D](wall-hook/Wall_Hook.f3d) |
| [8 mm cable clip](cable-clip-8mm) | Screw-down clip for routing 8 mm cable | 28 × 12.7 × 10 | [STL](cable-clip-8mm/Cable_Clip_8mm.stl) · [STEP](cable-clip-8mm/Cable_Clip_8mm.step) · [F3D](cable-clip-8mm/Cable_Clip_8mm.f3d) |

Click any STL file on GitHub to spin it in the built-in 3D viewer.

## Printing

These parts are designed for common FDM printers. PLA works for light loads; PETG is a better choice for the motor bracket, shaft coupler and anything near heat or outdoors. Check the fit of screw holes and shaft bores on your printer and adjust the F3D model if your printer runs tight.

## Repository layout

```
<part-name>/
  <Part>.stl    print-ready mesh
  <Part>.step   neutral CAD for SolidWorks, Onshape, FreeCAD and others
  <Part>.f3d    editable Fusion 360 design
images/         renders used in this README
```

## Need a custom part?

I design custom brackets, mounts, enclosures and adapters from your measurements or a sketch.
**[Hire me on Fiverr](https://www.fiverr.com/mugilezhil)** · **[Portfolio](https://mugilezhil54-dotcom.github.io)**

## License

[CC BY-NC 4.0](LICENSE): free to print, modify and share for non-commercial use with credit to Mugil E. Contact me for commercial use.
