# Contramão — Distrito 026

Arcade racing prototype by Fernando Vidal Porto, built with Godot 4 and GDScript. Driving, drift, nitro, police pursuit, garage and track selection.

[Published project and gameplay](https://onsav3seven.itch.io/contramao-distrito-026)

## Run from source
[Download the complete project](downloads/Contramao-Godot-Source.zip?raw=true), then extract it into `game/`. That directory contains the self-contained web-edition project used for this portfolio package. Open `game/project.godot` in Godot 4.7.2, let the editor finish importing assets, and press F5. The scene menu displays controls and game modes. This snapshot can differ from newer development files or the commercial download.

```powershell
godot --headless --editor --path game --import
godot --path game
godot --headless --path game --quit-after 120
```

## Export
Install the export templates matching Godot 4.7.2, open Project → Export, add Windows Desktop or Web, and export into `exports/`. Use the Compatibility renderer configured in the project. For browser hosting, serve all generated HTML/JS/WASM/PCK files together over HTTP; opening index.html with file:// is not supported.

[Watch the short gameplay clip](media/contramao-gameplay.mp4?raw=true). The source archive contains all resources for this snapshot. A Godot installation is required to run it; a precompiled Windows package is not included. The media is gameplay from the existing project, not pre-rendered promotional footage.

## Validation and limits
Import and headless startup are smoke checks, not a full playthrough or performance benchmark. Test driving controls and every mode on the target GPU and browser before release.

The root GDScript file is an earlier portfolio excerpt; `game/` is the runnable snapshot. Original code remains the author's property; third-party assets keep their own licenses. No general reuse license for game assets is implied.
