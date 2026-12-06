# NRL JARVIS Vision — Two-Hand Gesture Controller

A webcam-driven desktop controller prototype that uses the orientation of both hands as a virtual steering wheel. It includes a desktop cockpit interface, steering calibration, differential-drive mixing and a 2D vehicle simulator.

The project was developed as a modular vision-and-control experiment for robotics work. Physical hardware communication is deliberately disabled by default.

## What it does

1. Captures a webcam feed and tracks both hands.
2. Uses the line between the two palm centres to estimate steering orientation.
3. Calibrates a neutral hand position and filters movement to reduce jitter.
4. Converts steering and throttle inputs into left/right drive values.
5. Displays the input state and vehicle response in a desktop cockpit and 2D simulator.

If either hand is lost, the simulated command output returns to zero. The interface also provides an emergency-stop control.

## Technology

- Python 3.12
- OpenCV
- MediaPipe Tasks hand tracking, with an OpenCV-based fallback
- Tkinter desktop UI
- Pytest test suite

## Source bundle

The repository currently distributes the application source as `car opencv.zip`. Extract the archive before following the commands below. The project files described in the source bundle include the application entry point, camera and hand-tracking modules, steering logic, state handling, simulator, UI and tests.

## Setup (Windows)

Open PowerShell in the extracted project directory:

~~~powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
~~~

## Launch

~~~powershell
python main.py
~~~

## Run tests

~~~powershell
python -m pytest tests/ -v
~~~

The original project notes report a 140-test suite. Run the test command against the current extracted source to confirm the result for your environment and archive version.

## Using the virtual steering wheel

1. Sit in view of the webcam and extend both hands as though holding a steering wheel.
2. Keep both hands visible while the tracker establishes a stable pose.
3. Calibrate the neutral hand position using the cockpit control.
4. Enable the simulated controller.
5. Raise one hand and lower the other to turn the virtual wheel. Return both hands to a level position to centre steering.
6. Use the emergency-stop control to stop the simulated output.

The mapping is based on relative hand orientation, not on physical steering hardware.

## Safety and hardware integration

The communications module is disabled by default and uses a mock transport. The current default configuration is a simulator, not a validated physical motor controller.

Before connecting this project to a real vehicle or robot, independently validate the transport protocol, command limits, timeouts, loss-of-tracking behaviour and emergency-stop path on a safe test setup. Do not assume that simulator behaviour guarantees hardware safety.

## Project status

The repository contains a packaged source archive and this documentation. Keep the archive and this README in sync when the application structure or setup process changes.

## License

No open-source license is currently specified. All rights remain with the repository owner unless a license is added.
