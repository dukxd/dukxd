# Unreal Paradise

**A third-person environment study in Unreal Engine 5.7**  
Level design and lighting by [Harnoor Singh Bindra](https://github.com/dukxd)

[Explore the full screenshot gallery](https://harnoor-singh-bindra.onvoroa.com/unreal-paradise.html)

![A low sun over the mountain basin and the island ruins](images/paradise-sunset.webp)

I designed a ruined courtyard on a small island. My goal was to give players a landmark they could recognize from across the valley and a series of smaller spaces to explore once they arrived.

## 1. Make the destination visible

I placed the island between mountain ridges and left open water behind the ruins. From this angle, the two arches stand out against the reflected sky. Their openings help distinguish the courtyard from the surrounding rock.

![Stone arches silhouetted against sunlit water across the valley](images/paradise-horizon.webp)

## 2. Shape the route through the courtyard

| From above | Inside the ruins |
| --- | --- |
| ![Overhead view of the island footprint and surrounding channels](images/paradise-plan.webp) | ![Closer view of broken walls, columns and arches](images/paradise-arches.webp) |
| Water channels define the edges of the island. The outer walls give the courtyard a clear shape. | I varied the height of the broken walls so players can see over some sections and have to move around others. |

## 3. Use light to reveal openings

I set the sun low so the walls cast long shadows across the ground. Where a wall ends, a strip of light breaks up the shadow. Those gaps give players a clue about where they can pass through.

![Warm sunlight tracing the walls and gaps in the courtyard](images/paradise-walls.webp)

## Inside the project

The editor and game both start in `/Game/Maps/Paradise_Main`. The project uses the Third Person game mode, with Lumen configured for global illumination and reflections and Virtual Shadow Maps enabled.

## What I’d test next

I’d start a playtest at the edge of the basin and ask players to point out their destination. Then I’d watch which opening they choose when they reach the courtyard. That would tell me whether the arches and shadows work as navigation cues at player height.

This showcase contains screenshots and design notes. The Unreal project files and third-party assets are private.
