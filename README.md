# BEHAVIOR

A first-person psychological horror prototype built with **Godot 4.7.2 .NET, C#, and .NET 8**.

BEHAVIOR observes how the player moves, looks around, interacts with doors, and explores the environment. It uses these observations to build a behavioral profile, predict likely player reactions, and trigger adaptive environmental events.

The goal is to create a horror experience that responds to the player's behavior rather than relying entirely on predefined scares.

![Godot](https://img.shields.io/badge/Godot-4.7.2-478CBF?logo=godotengine&logoColor=white)
![C%23](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet)
![Status](https://img.shields.io/badge/Status-Prototype-orange)

## Features

### First-Person Exploration

- First-person movement, camera control, and sprinting.
- Interactive doors with different orientations.
- Prototype apartment environment with a living room, hallway, bedroom, bathroom, and storage room.
- Exploration of both illuminated and dark areas.

### Player Behavior Tracking

- Track movement, camera rotation, interactions, and room exploration.
- Record time spent in dark and illuminated areas.
- Collect contextual observations following interactions and environmental events.
- Store session observations for further analysis.

### Behavioral Prediction

- Predict the player's most likely next action based on previously observed behavior and context.
- Evaluate predictions against actual player reactions.
- Track recent prediction accuracy and Brier score.
- Adapt prediction probabilities using observations collected during the current session.

The prediction system is a custom statistical model based on contextual action frequencies. It is not a pretrained machine learning model.

### Behavioral Profile

The system calculates several behavioral metrics:

- **Exploration** — how actively the player explores the environment.
- **Curiosity** — tendency to investigate unfamiliar situations.
- **Avoidance** — tendency to move away from certain situations.
- **Repetition** — frequency of repeated behavioral patterns.
- **Predictability** — consistency of observed reactions.
- **Hesitation** — delays before taking action.
- **DarkAvoidance** — approximate tendency to avoid dark rooms.

The profile also includes confidence information based on the available observations.

### Adaptive Horror Events

The Behavior Director uses collected observations and behavioral predictions to select environmental events.

Currently implemented events include:

- **Adaptive Door Close** — a door can close on its own.
- **Adaptive Light Flicker** — the nearest light can briefly flicker.
- **Adaptive Object Movement** — an object in a recently visited room can subtly change its position.

These events are designed to respond to the player's behavior rather than occur only at fixed scripted moments.

### Diagnostics and Session Logging

- In-game diagnostic panel displaying behavioral metrics and system information.
- JSON session logs containing observations, predictions, events, and session statistics.
- Export session data with a keyboard shortcut for later inspection.

## Tech Stack

| Area | Technology |
|---|---|
| Engine | Godot 4.7.2 .NET |
| Language | C# |
| Framework | .NET 8 |
| Game Perspective | First-person 3D |
| Physics | Jolt Physics |
| Rendering | Mobile renderer |
| Data Logging | JSON |
| Environment Tools | Python |

## Architecture

The behavioral system is separated into tracking, prediction, profiling, and event-selection responsibilities.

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

- **BehaviorTracker** collects contextual information and player actions.
- **BehaviorModel** predicts likely reactions and evaluates prediction accuracy.
- **BehaviorProfile** calculates behavioral metrics from collected observations.
- **BehaviorDirector** uses the available behavioral information to select adaptive environmental events.

## Project Structure

```text
BEHAVIOR/
├── assets/                 # Game assets
├── data/                   # Data resources
├── docs/                   # Project documentation and roadmap
├── scenes/
│   └── main/               # Main environment and prototype scenes
├── scripts/
│   ├── behavior/           # Tracking, prediction, profiling, event logic
│   ├── interaction/        # Interaction systems and doors
│   └── environment/        # Rooms, lighting, and environmental objects
├── tools/                  # Environment generation utilities
├── project.godot           # Godot project configuration
├── BEHAVIOR.csproj         # C# project configuration
└── BEHAVIOR.sln            # Solution file
```

## Run Locally

### Requirements

- Godot 4.7.2 .NET
- .NET 8 SDK
- Windows or another supported Godot .NET platform

### Run the Project

```bash
git clone https://github.com/aemuw/BEHAVIOR.git
cd BEHAVIOR
```

1. Open `project.godot` in Godot 4.7.2 .NET.
2. Wait for the project assets to import.
3. Build the C# project using the **Build** button.
4. Press **F5** to run the prototype.

Make sure to use the .NET edition of Godot, as the project uses C# scripts.

## Controls

| Key | Action |
|---|---|
| WASD | Move |
| Shift | Sprint |
| Mouse | Look around |
| E | Interact with doors |
| Esc | Release the mouse cursor |
| F3 | Toggle the diagnostic panel |
| F4 | Save the current session log as JSON |

Session logs are stored in `user://sessions/`.

They can also be accessed through **Project → Open User Data Folder → sessions/**.

The game saves the session log when F4 is pressed and when the application closes, provided the session lasted longer than five seconds.

## Current Limitations

- BEHAVIOR is an early prototype, not a completed game or vertical slice.
- Prediction thresholds, weights, and adaptive event probabilities are still experimental.
- Some behavioral metrics, particularly DarkAvoidance, require further validation.
- Certain player movements after door interactions may currently be classified too broadly.
- The behavioral profile and statistical model reset between application launches.
- JSON session logs are stored separately and can be used for further analysis.

## Roadmap

### Completed

- [x] First-person movement, camera control, sprinting, and door interactions.
- [x] Prototype apartment environment with multiple rooms.
- [x] Behavioral tracking for movement, camera rotation, interactions, and room exploration.
- [x] Context-based statistical prediction model.
- [x] Prediction evaluation using recent accuracy and Brier score.
- [x] Behavioral profile with multiple player metrics.
- [x] Behavior Director and initial adaptive environmental events.
- [x] Diagnostic panel and JSON session logging.

### Planned

- [ ] Validate prediction accuracy and behavioral metrics through additional playtesting.
- [ ] Refine event probabilities, thresholds, and cooldowns.
- [ ] Implement additional adaptive events and environmental interactions.
- [ ] Add notes and track which information the player reads or ignores.
- [ ] Create a final results screen displaying the player's behavioral profile.
- [ ] Decide whether behavioral profiles should persist between sessions.
- [ ] Improve the visual presentation with additional PS1-inspired rendering effects.
- [ ] Add screenshots and a short gameplay video.

## Documentation

- [Roadmap](docs/ROADMAP.md)

