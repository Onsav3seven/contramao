# Architecture
```mermaid
flowchart TD
  Main[main.tscn] --> Racing[contramao.gd: scene / race / garage]
  Racing --> Vehicle[CharacterBody3D / steering / drift / nitro]
  Racing --> Chase[Police / opponents / pursuit]
  Racing --> HUD[HUD / camera / audio]
  Main --> Modes[abismo / fronteira / abducao / minuto]
  Assets[GLB models / textures / audio] --> Main
```
This project uses procedural scene construction in GDScript. Gameplay modules create nodes and wire their state directly. A separate Android variant exists locally and is not mixed into this desktop/web snapshot. The source is a prototype; large scripts should be split when further features justify the migration.
