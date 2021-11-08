# Graphics
**Graphics** is a module for drawing images, shapes or text on cameras or screen. It supports Z-ordering and etc.

## Constants
**PRIORITY** (table):
<details>
<summary>View fields</summary>

| Key          | Value |
|-------------------|-------|
| BG_COLOR          | -101  |
| LEVEL_BG          | -100  |
| FAR_BGO           | -95   |
| SIZEABLE          | -90   |
| BGO               | -85   |
| SPECIAL_BG        | -80   |
| BG_NPC            | -75   |
| WARPING_PLAYER    | -70   |
| BLOCK             | -65   |
| BG_EFFECT         | -60   |
| SPECIAL_NPC       | -55   |
| FROZEN_NPC        | -50   |
| NPC               | -45   |
| MESSAGE_ICON      | -40   |
| CLOWN_CAR         | -35   |
| HELD_NPC          | -30   |
| PLAYER            | -25   |
| FOREGROUND_BGO    | -20   |
| FOREGROUND_NPC    | -15   |
| FOREGROUND_BLOCK  | -10   |
| FOREGROUND_EFFECT | -5    |
| DEFAULT           | 0     |
| TEXT              | 3     |
| HUD               | 5     |

</details>

## Functions
<details>
<summary>View available general arguments</summary>

| Field                    | Description                    | Default Value              |
|--------------------------|--------------------------------|----------------------------|
| scene (or sceneCoords)   | Render to world space?         | false                      |
| targetCamera (or camera) | Render to which Camera object? | 0 (i.e all Camera objects) |
| shader                   | Shader                         | nil                        |
| uniforms                 | Shader uniforms                | nil                        |
| priority (or z or depth) | Render Priority                | PRIORITY.DEFAULT (0)       |
| color (or col)           | Tint                           | {1,1,1,1}                  |
| opacity (or alpha)       | Opacity                        | nil                        |
| blendMode                | Blend Mode                     | "alpha"                    |

</details>

**Graphics.draw(args (table))** - Used to draw images:
<details>
<summary>View available arguments</summary>



</details>