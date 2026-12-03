# Urban Digital Twin simulation runs

Download the simulation outputs and SQLite registry from the [latest release](https://github.com/Sanket-x/urban-digital-twin-runs/releases/latest).

| Download | Contents |
| --- | --- |
| `madrid-runs.zip` | Madrid simulation outputs |
| `greater-noida-and-test-runs.zip` | Greater Noida and test simulation outputs |
| `registry.sqlite` | Saved run names, scenario settings, and metrics for Compare |

## Install in Urban Digital Twin

1. Stop the app and back up your existing `experiments` folder.
2. Extract both ZIP files into the root of your [Urban Digital Twin project](https://github.com/Sanket-x/urban-digital-twin-v2). Each archive already contains the `experiments/runs/` path.
3. Put the downloaded `registry.sqlite` in `experiments/`. This replaces the active run list with the published snapshot.
4. Start the app from the project root with `python cli.py serve`, select a city, and open **Compare**.

The published registry uses paths relative to the project root so it can find the run folders on another computer.
