# F1 Telemetry Analyzer

A desktop application for analyzing and comparing telemetry from Formula 1 sessions. It uses data provided by [FastF1](https://docs.fastf1.dev/) and plots speed, RPM, throttle, brake, DRS, and gear against distance.

## Requirements

- Python 3.10 or later
- An Internet connection to download FastF1 data (especially for the first use)

## Installation

Clone the repository, create and activate a virtual environment, then install the dependencies:

```bash
git clone https://github.com/CiaoSonoDavide/F1_Telemetry_Analizer.git
cd F1_Telemetry_Analizer
python -m venv .venv
```

Activate the virtual environment:

```bash
# Linux/macOS
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install the required packages and launch the application:

```bash
python -m pip install -r requirements.txt
python main.py
```

## How It Works

1. Choose **Single Driver** or **Driver Comparison** mode.
2. Select a year, Grand Prix, and session type. The application loads the session data through FastF1 and lists the available drivers.
3. Select one or two drivers, choose the telemetry channels to display, and optionally enable corner markers.
4. Click **Load Analysis** to view the charts and fastest-lap metrics, including lap time and maximum speed.

In comparison mode, the two drivers' telemetry is aligned by distance. Downloaded data is stored in `.fastf1-cache` and reused in subsequent runs.
