# CrossRight

**Cross at the Right Place. Arrive Safely.**

CrossRight is a digital road-safety and pedestrian behaviour-change concept. It aims to encourage pedestrians to use designated crossing points and develop safer, repeatable road-crossing habits.

## Behaviour-change approach: Persuasive Systems Design (PSD)

The interface is organised around the four PSD categories:

1. **Primary Task Support** — help people identify designated crossing options and understand a safer crossing routine.
2. **Dialogue Support** — provide prompts, reminders, encouragement and progress feedback.
3. **System Credibility Support** — present clear, consistent safety guidance and distinguish verified information from demonstration content.
4. **Social Support** — encourage shared safety habits and community participation.

## Current prototype

The current front-end is a responsive, single-page HTML/CSS/JavaScript prototype. It includes:
- CrossRight identity and road-safety landing page
- Designated crossing guidance
- Pause, Look, Listen, Cross learning prompts
- A demonstration safe-crossing check-in and progress display
- Placeholder safety reminders and community challenge

## Important prototype limitations

- Crossing locations are illustrative examples, not verified live locations.
- GPS, maps, route planning, user accounts, persistent progress, push notifications, analytics and backend services are not yet implemented.
- The check-in counter is session-only and is not proof that a crossing occurred.
- Safety advice should be reviewed against applicable local road-safety guidance before public deployment.

## Run locally

Open `index.html` in a modern web browser. The page uses Google Fonts; the core interface does not require a build step.

## Documentation

Project planning, research, requirements, architecture, design and quality documents are maintained in the [`docs/`](docs/README.md) directory. Start with the [documentation index](docs/README.md).

## Project direction

The next development stage should validate the target users and behaviour-change problem, define measurable behaviour outcomes, and then implement location-aware crossing discovery using reliable, verified crossing data.
