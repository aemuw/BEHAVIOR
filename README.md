# BEHAVIOR

A first-person psychological horror prototype built with **Godot 4.7.2 .NET, C#, and .NET 8**.

BEHAVIOR observes how the player moves, looks around, interacts with doors, and explores the environment. It uses these observations to build a behavioral profile, predict likely player reactions, and trigger adaptive environmental events.

The goal is to create a horror experience that responds to player behavior rather than relying only on fixed scripted scares.

![Godot](https://img.shields.io/badge/Godot-4.7.2-478CBF?logo=godotengine&logoColor=white)
![C%23](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet)
![Status](https://img.shields.io/badge/Status-Prototype-orange)

## Features

### First-Person Exploration

- First-person movement, camera control, and sprinting.
- Interactive doors.
- Prototype apartment environment with a living room, hallway, bedroom, dark bathroom, and dark storage room.
- Exploration of illuminated and dark spaces.

### Player Behavior Tracking

- Tracks movement, camera rotation, interactions, spatial exploration, and room visits.
- Records time spent in dark and illuminated rooms.
- Measures focus duration, hesitation before interaction, revisited locations, backtracking, and repeated actions.
- Creates contextual observations after door interactions, object interactions, and room entries.

### Behavioral Prediction

- Predicts the most likely player reaction from the current context and prior observations.
- Evaluates predictions against actual reactions.
- Tracks recent prediction performance and Brier score.
- Updates contextual action frequencies during the current session.

The prediction system is a custom statistical model. It is not a pretrained machine learning model.

### Behavioral Profile

The system calculates these player metrics:

- **Exploration** — activity in discovering new parts of the environment.
- **Curiosity** — tendency to investigate unfamiliar situations.
- **Avoidance** — tendency to move away from situations.
- **Repetition** — frequency of repeated behavioral patterns.
- **Predictability** — consistency of observed reactions.
- **Hesitation** — delay before interaction.
- **DarkAvoidance** — approximate tendency to avoid dark rooms.

Each metric includes a confidence value based on the available session data.

### Adaptive Horror Events

`BehaviorDirector` evaluates completed observations and selects eligible events using prediction results, context, probabilities, and cooldowns.

Implemented events:

- **Adaptive Door Close** — a door can close independently.
- **Adaptive Light Flicker** — the nearest light can flicker.
- **Adaptive Object Movement** — an object in a recently visited room can change position.

### Diagnostics and Session Logging

- In-game diagnostic panel with movement, look, spatial, interaction, profile, prediction, and event information.
- JSON logs with observations, predictions, events, and session data.
- Press **F4** to save a log. Sessions longer than five seconds are also saved on application close.

## Tech Stack

| Area | Technology |
|---|---|
| Engine | Godot 4.7.2 .NET |
| Language | C# |
| Framework | .NET 8 |
| Perspective | First-person 3D |
| Physics | Jolt Physics |
| Renderer | Godot Mobile renderer |
| Session logging | JSON |

## Architecture

```text
Player / Doors / Room Zones
          |
          v
    BehaviorTracker
          |
          +----------------------+
          |                      |
          v                      v
    BehaviorModel         BehaviorProfile
          |                      |
          v                      |
 Prediction Evaluation           |
          |                      |
          +----------+-----------+
                     |
                     v
              BehaviorDirector
                     |
                     v
             Adaptive Events
```

- **BehaviorTracker** collects player actions and contextual observations.
- **BehaviorModel** predicts actions and evaluates prediction quality.
- **BehaviorProfile** derives player metrics and their confidence.
- **BehaviorDirector** decides whether an adaptive event should run.

## Project Structure

```text
BEHAVIOR/
├── docs/                    # Roadmap and project documentation
├── scenes/                  # Godot scenes
├── scripts/
│   ├── behavior/            # Tracking, prediction, profiling, events, logging
│   ├── environment/         # Room zones and environment logic
│   ├── interaction/         # Interaction and door systems
│   └── player/              # First-person controller
├── project.godot            # Godot project configuration
├── BEHAVIOR.csproj          # C# project configuration
└── BEHAVIOR.sln             # Solution file
```

## Run Locally

### Requirements

- Godot 4.7.2 .NET
- .NET 8 SDK
- A platform supported by Godot .NET

```bash
git clone https://github.com/aemuw/BEHAVIOR.git
cd BEHAVIOR
```

1. Open `project.godot` using Godot 4.7.2 .NET.
2. Wait for Godot to import the assets.
3. Build the C# project.
4. Press **F5** to run the prototype.

Use the .NET edition of Godot because the project contains C# scripts.

## Controls

| Key | Action |
|---|---|
| WASD | Move |
| Shift | Sprint |
| Mouse | Look around |
| E | Interact |
| Esc | Release mouse cursor |
| F3 | Toggle diagnostics |
| F4 | Save a JSON session log |

Session logs are saved to `user://sessions/`. In Godot, open them through **Project → Open User Data Folder**.

## Current Limitations

- This is an early prototype, not a finished game or vertical slice.
- Prediction thresholds, event probabilities, and cooldowns still need playtesting.
- `DarkAvoidance` and some interaction classifications need validation.
- The behavioral model and profile reset between launches.
- Screenshots and gameplay footage have not yet been added.

## Roadmap

### Completed

- [x] First-person movement, sprinting, camera control, and door interaction.
- [x] Prototype apartment environment.
- [x] Movement, look, interaction, spatial, and room behavior tracking.
- [x] Contextual statistical prediction model.
- [x] Prediction evaluation with accuracy and Brier score.
- [x] Behavioral profile with confidence values.
- [x] Behavior Director and initial adaptive events.
- [x] Diagnostic panel and JSON session logs.

### Planned

- [ ] Validate the model and metrics through playtesting.
- [ ] Refine thresholds, probabilities, and cooldowns.
- [ ] Add further adaptive events and environmental interactions.
- [ ] Add notes and measure whether players read or ignore them.
- [ ] Create a final screen showing the player profile.
- [ ] Decide whether profiles should persist between sessions.
- [ ] Add PS1-inspired rendering effects.
- [ ] Add screenshots and a short gameplay video.

## Documentation

- [Roadmap](docs/ROADMAP.md)
