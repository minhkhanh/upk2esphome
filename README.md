# ltchiptool-gui

A GUI application for ltchiptool with ESPHome OTA and UPK2ESPHome integration.

## Prerequisites

- Python 3.13 or higher
- Git
- uv (Python package manager)

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/minhkhanh/upk2esphome
cd upk2esphome
```

### 2. Install uv

If you don't have uv installed, install it using one of the following methods:

#### On macOS/Linux:
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

#### On Windows:
```bash
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

#### Alternative installation methods:
```bash
# Using pip
pip install uv

# Using pipx
pipx install uv

# Using Homebrew (macOS)
brew install uv
```

### 3. Install Dependencies

Use uv to install the project dependencies:

```bash
uv sync
```

## Running the Application

### Method 1: Using uv run
```bash
uv run python __main__.py
```

### Method 2: Using Python directly (after activating virtual environment)
```bash
# Activate the virtual environment created by uv
source .venv/bin/activate  # On macOS/Linux
# or
.venv\Scripts\activate     # On Windows

# Run the application
python __main__.py
```

### Method 3: Using uv run with module
```bash
uv run python -m ltchiptool-gui
```

## Dependencies

This project includes the following main dependencies:

- **ltchiptool** (>=4.12.1) - Core ltchiptool functionality
- **ltchiptool-esphome-ota** (>=1.4.0) - ESPHome OTA support
- **upk2esphome** (>=1.15.0) - UPK to ESPHome conversion
- **wxpython** (>=4.2.3) - GUI framework
- **zeroconf** (>=0.147.0) - Network service discovery

## Development

### Setting up Development Environment

1. Clone the repository with submodules:
```bash
git clone --recursive <repository-url>
cd ltchiptool-gui
```

2. Install development dependencies:
```bash
uv sync --dev
```

3. Activate the virtual environment:
```bash
source .venv/bin/activate  # On macOS/Linux
# or
.venv\Scripts\activate     # On Windows
```

## Troubleshooting

### Common Issues

1. **Python version compatibility**: Ensure you have Python 3.13 or higher installed.
2. **uv not found**: Make sure uv is properly installed and added to your PATH.
3. **GUI not displaying**: Ensure you have the necessary GUI libraries installed for your operating system.

### Getting Help

If you encounter any issues, please check the documentation for the individual components:
- [ltchiptool documentation](https://github.com/libretiny-eu/ltchiptool)
- [upk2esphome documentation](https://github.com/libretiny-eu/upk2esphome)

## License

Please refer to the individual component licenses for licensing information.