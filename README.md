# ChemVis AR — Interactive Molecular Visualizer

> An augmented reality chemistry tool that lets you interact with 3D molecular structures in real space using hand tracking.

---

## The Problem

Organic chemistry is notoriously hard to understand from 2D diagrams on a whiteboard. Bond angles, molecular geometry, electron clouds, and spatial orientation are three dimensional concepts being taught on a flat surface. Students consistently struggle with this gap between representation and reality.

ChemVis AR bridges that gap by bringing molecules into physical space — where you can see them, rotate them with your hands, and interact with them in real time.

---

## The Vision

A teacher stands in front of a class. They select a molecule — say, benzene. A 3D molecular model appears overlaid in real space via a depth camera and projector setup. The teacher reaches out and rotates it with their hands. Students see the actual 3D geometry, bond angles, and electron density in real time. No headsets, no screens between the teacher and the class.

Key interactions:
- Select molecules from a built-in library or scan a drawn structural formula
- Rotate and scale the molecule with hand gestures
- Highlight specific bonds, atoms, or functional groups
- View electron density clouds, bond angles, and molecular properties as overlays
- Switch between different representations — skeletal, ball and stick, space filling

---

## Planned Tech Stack

| Layer | Technology |
|---|---|
| Molecular data | RDKit + PubChem API |
| 3D geometry generation | RDKit, PyMol |
| Hand tracking | TouchDesigner + Intel RealSense / Kinect |
| Real time rendering | TouchDesigner (Windows/Nvidia) |
| AR overlay | OpenCV + PyOpenGL |
| Interaction logic | Python |
| Molecule library | PubChem API (100M+ compounds) |

---

## Roadmap

### Phase 1 — 2D Prototype 
- [ ] Basic molecule renderer using RDKit
- [ ] Select molecule from library, display 2D structure
- [ ] Simple Pygame or Matplotlib interactive viewer

### Phase 2 — 3D Visualization 
- [ ] Generate accurate 3D coordinates from molecular formula
- [ ] Real time 3D rendering with rotation and zoom
- [ ] Molecule property overlays (bond angles, atom labels)

### Phase 3 — Hand Tracking Integration 
- [ ] Integrate TouchDesigner hand tracking via RealSense depth camera
- [ ] Map hand gestures to molecule rotation and scaling
- [ ] Classroom projector setup — molecule visible to audience

### Phase 4 — AR Overlay
- [ ] OpenCV camera feed integration
- [ ] Real space molecule overlay
- [ ] Scan drawn structural formula and recognize molecule (ML)

### Phase 5 — Full Product
- [ ] Polish UI and molecule library
- [ ] Teacher/student mode
- [ ] Export and share sessions

---

## Hardware Requirements (Phase 3+) (stuff that i dont have)

- Windows machine with Nvidia GPU (GTX 1660 minimum)
- Intel RealSense D435 or Microsoft Kinect v2 for depth/hand tracking
- Projector for classroom display

---

## Why This Exists

Built by a chemistry student who always struggled to visualize 3D molecular geometry from 2D diagrams. If a tool like this had existed in school, organic chemistry would have made a lot more sense a lot sooner.

---

## Status

Currently in research and planning phase. Active development begins January 2027. Primary project through undergraduate study.

---

## Author

CreaBiza
Finance technologist, building at the intersection of code and real world problems.
