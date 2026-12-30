# Reactor Meltdown

**A first-person escape room built in Unreal Engine 5.7**  
Gameplay programming and level design by [Harnoor Singh Bindra](https://github.com/dukxd)

[Explore the full project gallery](https://harnoor-singh-bindra.onvoroa.com/reactor-meltdown.html)

The reactor is failing. Find a keycard, power the generator with a fusion battery and reach the exit before the timer hits zero.

| A-01 · Find the keycard | B-02 · Restore power |
| --- | --- |
| ![The locked door and interaction prompt](images/gameplay-a2.webp) | ![Generator marked with yellow hazard stripes](images/gameplay-generator.webp) |
| I lit the door in warm red so players can spot their goal before they find the card. | I switched to cool lighting and used hazard stripes to separate the generator from the wall. |

## How the interaction works

I wanted the same **E** prompt to work on a keycard, a door and a generator. The player character handles targeting. Each object decides what happens when the player interacts.

### 1. Find the target

A line trace checks what the player is looking at. If the hit actor implements my `BPI_Interactable` interface, the character shows the UMG interaction prompt. Looking away hides it.

![Character Blueprint for targeting and prompt visibility](images/bp-interaction.webp)

### 2. Check the keycard

The door checks whether the player has the keycard. A failed attempt gives a hint. A successful check starts a Timeline that slides the door open. The generator uses the same interface but checks for a fusion battery.

![Door Blueprint with keycard check and Timeline](images/bp-door.webp)

### 3. Resolve the countdown

I kept the countdown in `BP_TimerManager` so each puzzle can run independently. The timer ticks once a second. Reaching zero triggers the failure screen, while crossing the exit in time triggers victory.

![Timer manager Blueprint with countdown and game-over events](images/bp-timer.webp)

## What I would change next

The generator currently finds the powered door by class. For a level with several generators, I would give each one a reference to its own door so activating it always unlocks the intended route.

This repository contains gameplay screenshots and Blueprint diagrams. The editable Unreal project and third-party assets are private.
