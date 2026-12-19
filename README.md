# Smart Garden

Smart Garden is an open project to monitor growing conditions, automate watering, and learn what helps plants thrive.

**Status:** Planning the first moisture trial. No hardware is required to [try the sample readings](docs/wiki/Try-the-sample-readings.md).

[Field guide](docs/wiki/Home.md) | [Work board](https://github.com/users/AlexanderStephenThompson/projects/6) | [Milestones](https://github.com/AlexanderStephenThompson/smart-garden/milestones) | [GitHub Actions](https://github.com/AlexanderStephenThompson/smart-garden/actions)

## Goals

- Track soil moisture, temperature, humidity, and light over time.
- Use sensor readings to guide watering, with limits to prevent overwatering.
- Visualize readings alongside watering events to see how conditions change.
- Document the parts, wiring, and setup so others can reproduce the build.

## Project layout

| Folder | Purpose |
| --- | --- |
| [Hardware](hardware/) | Parts lists, wiring diagrams, and enclosures |
| [Firmware](firmware/) | Microcontroller code for sensors and actuators |
| [Software](software/) | Data collection, storage, dashboards, and analytics |
| [Docs](docs/) | Design decisions and build logs |

## First milestone

Log soil moisture for one plant through a watering and drying cycle. Compare the readings with manual observations before choosing a watering threshold.

## License

[MIT](LICENSE)
