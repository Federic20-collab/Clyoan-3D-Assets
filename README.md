# Clyoan 3D Assets

Build a forest, furnish a room or try an animated vehicle. The collection includes editable **Blender** scenes, **glTF 2.0** models in GLB format, textures, studio previews and illustrated license records.

[**Download the complete collection (.7z)**](https://github.com/Federic20-collab/Clyoan-3D-Assets/releases/latest/download/Clyoan-3D-Assets.7z) · [Release notes](https://github.com/Federic20-collab/Clyoan-3D-Assets/releases/latest) · [What's inside](#whats-inside) · [Get started](#get-started) · [Verify the download](#verify-the-download) · [Licenses](#licenses)

**Use the .7z download for the models.** GitHub’s **Code → Download ZIP** and **Source code** links contain the guides, previews and records only. You can open the complete collection without installing Git.

![SUV 06 in dark green with mud along the doors, shown from the front and side.](Vehicles/Design%20references/Previews/SUV-06.png)

*SUV 06 · Vehicles, edition 01.* Use the static GLB for a parked vehicle or play the eight-second demonstration in the animated GLB. [View the illustrated record](Vehicles/Public%20license%20record.pdf)

## What's inside

The [December 2026 release](https://github.com/Federic20-collab/Clyoan-3D-Assets/releases/tag/v2026.12.26) contains **119 files** in five folders. Select a folder name for its guide or open the PDF to see the models and their license records.

| Folder | Models and variants | Illustrated record |
| --- | --- | --- |
| [Animals](Animals/START%20HERE.txt) | Wolf 01, a static northern timber wolf in a winter coat. No rig or animation. | [Edition 01](Animals/Public%20license%20record.pdf) |
| [Environment](Environment/START%20HERE.txt) | Twelve trees and a saguaro cactus, from silver birch and English oak to coconut palm and African baobab. | [Edition 03](Environment/Public%20license%20record.pdf) |
| [Furniture & Props](Furniture%20%26%20Props/START%20HERE.txt) | An animated safe and two animated doors, plus a library bookcase, walnut table and chair. | [Edition 04](Furniture%20%26%20Props/Public%20license%20record.pdf) |
| [Vehicles](Vehicles/START%20HERE.txt) | SUV 06 with static and animated versions. | [Edition 01](Vehicles/Public%20license%20record.pdf) |
| [Weapons](Weapons/START%20HERE.txt) | VORAN R5 and KORVEN KSR-7 fictional game props, with a separate holographic sight and mounted variants. | [Edition 01](Weapons/Public%20license%20record.pdf) |

| [African baobab](Environment/Design%20references/Previews/African-Baobab.png) | [IRONVAULT M-420](Furniture%20%26%20Props/Design%20references/Previews/IRONVAULT-M-420.png) | [Walnut chair 01B](Furniture%20%26%20Props/Design%20references/Previews/Walnut-Chair-01B.png) |
| :---: | :---: | :---: |
| ![African baobab](Environment/Design%20references/Previews/African-Baobab.png) | ![IRONVAULT M-420 safe](Furniture%20%26%20Props/Design%20references/Previews/IRONVAULT-M-420.png) | ![Walnut chair 01B](Furniture%20%26%20Props/Design%20references/Previews/Walnut-Chair-01B.png) |

## Get started

1. Download `Clyoan-3D-Assets.7z` and extract it with [7-Zip](https://www.7-zip.org/) or another compatible app. The December download is **709 MB** and expands to **2.6 GB** before you unpack any models.
2. Open `03 - PUBLIC RELEASES`, choose a category and read `START HERE.txt`. Extract either the collection ZIP or an individual model ZIP into an empty folder. Both options include the files for that model.
3. Read the package’s `README.txt`. Open the `.blend` file to edit the scene, keeping the supplied map folders in place, or import a `.glb` into a compatible viewer or game engine.

**Try one model first.** Extract `Animals/Individual animals/Wolf-01-Public.zip` and open `Animals/Wolf-01/Wolf-01-Static.glb` inside it. The GLB includes all three texture maps. The editable Blender file and four studio views are in the same model folder.

## Verify the download

For [v2026.12.26](https://github.com/Federic20-collab/Clyoan-3D-Assets/releases/tag/v2026.12.26), the SHA-256 of `Clyoan-3D-Assets.7z` is

```text
e64976b0fedf702839b8150b40bdad51be06a165b67118e137c0d424247648f4
```

On Windows, run this in PowerShell from the download folder and compare the result with the value above.

```powershell
(Get-FileHash -LiteralPath .\Clyoan-3D-Assets.7z -Algorithm SHA256).Hash
```

Each category also has a checksum list for the ZIPs inside the download. [Animals](Animals/SHA256SUMS.txt) · [Environment](Environment/SHA256SUMS.txt) · [Furniture & Props](Furniture%20%26%20Props/SHA256SUMS.txt) · [Vehicles](Vehicles/SHA256SUMS.txt) · [Weapons](Weapons/SHA256SUMS.txt)

## Licenses

The default for this repository is [CC0 1.0 Universal](LICENSE). Clyoan dedicates the original artwork, data and documentation in this repository to the public domain to the extent of the rights Clyoan holds. Separate notices take precedence for the materials they cover.

The optional `VERIFY.py` utility in the release packages uses **0BSD**. Each package’s `LICENSE.txt`, `MANIFEST.csv` and `PROVENANCE.txt` describe the terms for individual files and the use of AI assistance. Third-party materials and license texts retain their own terms.

The design galleries include AI-generated concepts and reference records with separate terms. Check the relevant notice before reusing those materials.

[Environment](Environment/Design%20references/REFERENCE%20TERMS.txt) · [Furniture & Props](Furniture%20%26%20Props/Design%20references/REFERENCE%20TERMS.txt) · [Vehicles](Vehicles/Design%20references/REFERENCE%20TERMS.txt) · [Weapons](Weapons/Design%20references/REFERENCE%20TERMS.txt)
