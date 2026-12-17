# Topo Lines (FFGL effect for Resolume)

Draws topographic contour lines that follow the luminance of the incoming image.

## Build (Intel Mac)
    git clone https://github.com/resolume/ffgl.git
    cmake -S . -B build -DFFGL_DIR=/path/to/ffgl -DCMAKE_BUILD_TYPE=Release
    cmake --build build --config Release
    cp -R build/TopoLines.bundle ~/Documents/Resolume\ Arena/Extra\ Effects/

(Windows: same CMake commands, output is TopoLines.dll.)

## Parameters
- Levels: number of elevation bands (4-60)
- Thickness / Smooth: line width and pre-blur, in pixels
- Detail: local contrast boost so flat footage still produces contours
- Index Every / Index Weight: every Nth line is heavier, like map index contours
- Offset / Animate: shift the contour levels; Animate scrolls them (centre = stopped)
- Hillshade, Elevation Tint: relief shading and layered map colours
- Invert: flips high and low
- Ground: transparent (0) / source image (0.5) / solid paper (1)
- Line Color, Paper Color

## Build on GitHub (no local toolchain needed)
1. Create a new GitHub repo and push this folder to it (`main` branch).
2. Open the repo's **Actions** tab. The "Build Topo Lines" workflow runs on every push.
   You can also start it by hand with **Run workflow**.
3. When it finishes, open the run and download the artifacts at the bottom:
   `TopoLines-macos-intel` (a zip containing `TopoLines.bundle`) and `TopoLines-windows` (`TopoLines.dll`).
4. To publish a release with both files attached, push a tag: `git tag v1.0 && git push origin v1.0`.

## Install on Windows 11
1. Download `TopoLines-windows` from the Actions run and unzip it to get `TopoLines.dll`.
2. Copy it to `Documents\Resolume Arena\Extra Effects\` (use `Resolume Avenue` for Avenue).
3. Restart Resolume. Topo Lines appears under Effects > FFGL.
4. If it doesn't show up, right-click the DLL > Properties and tick **Unblock** if present, then restart.
