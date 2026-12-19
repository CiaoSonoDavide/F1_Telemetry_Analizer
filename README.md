# F1 Telemetry Analyzer

A Python desktop application for analyzing Formula 1 session telemetry and comparing drivers' fastest laps. The graphical interface is built with PySide6, charts are rendered with Matplotlib, and session data is provided by [FastF1](https://docs.fastf1.dev/).

## Features

- **Single Driver Analysis:** View the selected driver's fastest lap and maximum speed.
- **Driver Comparison:** Compare two drivers' fastest laps, with telemetry aligned by track distance.
- **Telemetry Charts:** Plot speed, RPM, throttle, brake, DRS, and gear.
- **Session Selection:** Choose a season, Grand Prix, and session type from the desktop interface.
- **Corner Markers:** Optionally display track corner markers on the charts.
- **Local Cache:** Reuse downloaded FastF1 data on later runs.

## Requirements

- Python 3.10 or later
- Internet connection to retrieve session data
- FastF1 data access. Depending on the data requested and current Formula 1 access rules, an F1TV account or subscription may be required.

## Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/CiaoSonoDavide/F1_Telemetry_Analizer.git
   cd F1_Telemetry_Analizer
   ```
2. **Create and activate a virtual environment:**

   Linux/macOS:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

   Windows PowerShell:
   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```
3. **Install dependencies:**
   ```bash
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt
   ```
4. **Start the application:**
   ```bash
   python main.py
   ```

## Usage

1. Select **Single Driver** or **Driver Comparison** in the Mode panel.
2. Choose a year, Grand Prix, and session type. The application loads the session and populates the driver selectors.
3. Choose the telemetry channels to plot and whether to show curve markers.
4. Select one driver for single-driver analysis, or two different drivers for comparison.
5. Click **Load Analysis**. The charts and fastest-lap metrics will appear in the main panel.

The first load of a session can take longer while FastF1 retrieves and processes data. Subsequent loads can use the `.fastf1-cache` directory created in the project root.

## Troubleshooting

### Session fails to load or `DataNotLoadedError` appears

Update FastF1 in the active virtual environment:

```bash
python -m pip install --upgrade fastf1
```

If FastF1 asks you to authenticate, follow its prompt or use its authentication command:

```bash
python -m fastf1 auth f1tv --authenticate
```

FastF1's authentication and data-access requirements can change with Formula 1's services. Check the [FastF1 authentication guide](https://docs.fastf1.dev/api_reference/accounts_auth.html) if access is still denied. An account login alone may not grant access to every data type or session.

## Project Structure

```text
F1_Telemetry_Analizer/
├── analytics/       # Telemetry preparation and distance interpolation
├── core/            # Session loading and lap helpers
├── data/            # FastF1 schedules and driver data
├── desktop/         # PySide6 interface, pages, charts canvas, and worker
├── visualization/  # Telemetry chart creation
├── main.py          # Application entry point
├── requirements.txt # Python dependencies
└── README.md
```

## License

This project is licensed under the [MIT License](LICENSE).
