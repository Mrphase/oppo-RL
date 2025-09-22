# Copilot Coding Agent Instructions for oppo-RL

## Project Overview
This repository implements reinforcement learning (RL) agents and utilities for dynamic voltage and frequency scaling (DVFS) and performance/power analysis on Android devices. It includes RL agent implementations, data collection scripts, analysis tools, and device-specific utilities.

## Key Components
- `device/`: RL agent implementations (A2C, AC, DQN, PPO, TD3), training utilities, and plotting scripts. Data and result folders are also here.
- `oneplus_maml/`, `oneplus12/`: Device- or experiment-specific RL models, environments, and data processing scripts.
- `power/`: Power measurement, curve fitting, and socket communication scripts.
- `utils/`: Shared utilities for FPS measurement, socket communication, and configuration.
- `native/`: JNI/C++ code for device-side data collection and performance measurement.

## Developer Workflows
- **Training RL Agents:** Run scripts in `device/` or device-specific folders (e.g., `python device/agent_DQN.py`).
- **Data Collection:** Use scripts like `get_fps.py`, `extract_metrics.py`, or device-specific scripts in `oneplus12/` and `oneplus_maml/`.
- **Power Analysis:** Use scripts in `power/` (e.g., `python power/get_power.py`).
- **Plotting/Analysis:** Use `plot.py` or scripts in `native/files/` for visualization.
- **Shell/Batch Scripts:** `.ps1`, `.sh`, and `.bat` scripts automate device interaction and data collection.

## Project Conventions
- RL agent scripts are named as `agent_{ALGO}.py` and reside in `device/`.
- Data and result CSVs are stored in subfolders under `device/` and device-specific folders.
- Models are saved in `models/` and `save_model/`.
- Use `config.ini` in `utils/` or `native/jni/` for configuration.
- Prefer Python 3.8+ and install dependencies as needed per script (no global requirements.txt).

## Integration Points
- JNI/C++ code in `native/` integrates with Python scripts for device data collection.
- Socket communication scripts (`send_socket.py`, `send_socket_for_power.py`) are used for inter-process/device communication.

## Examples
- Train a DQN agent: `python device/agent_DQN.py`
- Collect FPS data: `python get_fps.py` or `python oneplus12/collect_data.py`
- Analyze power: `python power/get_power.py`

## Tips for AI Agents
- Always check for device-specific scripts in `oneplus12/` and `oneplus_maml/` before generalizing workflows.
- When adding new RL algorithms, follow the naming and structure in `device/`.
- For new data types, update both collection and plotting scripts.
- Use existing socket and JNI integration patterns for new device communication features.

---
For further details, inspect the relevant script or folder. If a workflow is unclear, ask for clarification or check for device-specific variants.
