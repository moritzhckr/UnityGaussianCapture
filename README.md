# UnitySplatCapture

Unity-Tool zur Erstellung synthetischer Trainingsdaten für Gaussian Splatting. Rendert Szenen aus verschiedenen Kameraperspektiven und exportiert COLMAP-kompatible Daten für GS-Training.

> **Fork von:** [KillianCartelier/UnityGaussianCapture](https://github.com/KillianCartelier/UnityGaussianCapture)
> **Angepasst von:** Fraunhofer IAO - Team eXtended Environments

![Tool Overview](docs/images/Result.gif)

---

## Anwendungsfall: Baukran-Simulation

Dieses Tool wird im Rahmen des **Leonhard Weiss Pilotprojekts** verwendet, um verschiedene Kamera-Konfigurationen für die Baufortschrittsdokumentation zu evaluieren:

- Simulation von Kranbewegungen (Schwenk, Auslegerfahrt, Heben/Senken)
- Rendering aus verschiedenen Kranpositionen
- Export für Gaussian Splatting Training
- Vergleich verschiedener Aufnahme-Szenarien

---

## Features

- **Transparent rendering support**
- **Sequence recording for 4DGS**
- **Automatic PostShot training after capture**
- **MeshCollider generation and refresh for SkinnedMeshRenderers** (for point cloud creation)
- **Export formats**: `.psht`, `.ply`
- **Training profiles**: `Splat3`, `MCMC`, `ADC`
- **Dome Capture** and **Volume Capture** modes

---

## UI Overview

### Camera Settings
- **Camera**: Select the Unity camera used for capture
- **Resolution**: Width and height in pixels
- **PointCloud/View**: Number of points per view

### Capture Runtime
- **Enable Runtime Capture**
- **FPS / Duration**: Control frame rate and capture length
- **Train On PostShot**: Automatically launch training after capture
- **PostShot CLI Path**: Path to `postshot-cli.exe`
- **Training Steps**: Number of training iterations

### Output Format
- Choose between `.psht` and `.ply`

### Training Profile
- Select from `Splat3`, `MCMC`, or `ADC`

### Output Folder
- Choose the destination folder for exported data

---

## Dome Capture

Capture views around a target using a dome configuration:

- **Target**: Transform to orbit
- **Number of Rings**
- **Views per Ring**
- **Radius**
- **Height**

---

## Volume Capture

Capture views within a 3D volume grid:

- **Volume Center**: X, Y, Z coordinates
- **Volume Size**: Dimensions in X, Y, Z
- **Subdivisions**: Number of grid divisions along each axis
- **Show Grid**: Toggle grid visualization

---

## Installation (via Unity Package Manager)

1. Open your Unity project
2. Go to **Window > Package Manager**
3. Click the **+** button (top-left) > **Add package from Git URL...**
4. Paste the repository URL
5. Click **Add**

---

## Usage

1. Add the `Camera Dome Gizmo` component to a GameObject
2. Add `Mesh Collider` component to objects in your scene
3. Configure camera, capture mode, and output settings
4. Click **Capture and Export COLMAP** to start the process
5. If enabled, PostShot training will launch automatically

![How To Use](docs/images/HowTo.gif)

---

## Requirements

- Unity 6.x (oder 2022.3+)
- [PostShot](https://jawset.com/postshot) (optional, for training)
- Editor Coroutines Package (`com.unity.editorcoroutines`)

---

## Credits

- **Original:** [KillianCartelier/UnityGaussianCapture](https://github.com/KillianCartelier/UnityGaussianCapture)
- **Fork & Anpassungen:** Fraunhofer IAO, Team eXtended Environments
