# Jucy Personal Voice Assistant

Jucy is a Windows-based Python voice assistant that listens for the wake word **“Cherry”**, converts speech to text, speaks responses, and performs desktop or smart-device actions.

> The project name is Jucy, while the default wake word and some response text currently refer to “Cherry.”

## Features

- Continuous microphone listening and Google Speech Recognition
- Text-to-speech responses through `pyttsx3`
- WolframAlpha answers for questions beginning with words such as `what`, `how`, `where`, `who`, `why`, or `when`
- Google and YouTube searches
- Direct website opening
- Media playback, volume, previous-track, and next-track controls
- Opening applications through Windows commands
- Windows shutdown, restart, and log-off commands
- Optional ESP-based smart light, fan, and door control
- Optional local startup and wake notification sounds

## Requirements

- Windows 10 or Windows 11
- Python 3
- A microphone
- Internet access
- A WolframAlpha App ID
- Optional: two ESP devices exposing the HTTP endpoints used in `Main.py`

## Installation

Clone the repository:

```bash
git clone https://github.com/thewhiteant/Jucy_Personal_Voice_Assistant.git
cd Jucy_Personal_Voice_Assistant
```

Create and activate a virtual environment:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Install the dependencies:

```powershell
pip install -r requirements.txt
```

### Windows audio setup

`pyaudio` and `pyttsx3` may require Windows-compatible system components. If installation fails, install the matching prebuilt PyAudio wheel for your Python version or resolve the package build requirements, then retry:

```powershell
pip install pyaudio
```

## Configuration

Before running the assistant, open `Main.py` and review these values:

- Replace the hard-coded WolframAlpha `app_id` with your own App ID.
- Confirm that `sapi5` voice selection and the voice index suit your Windows system.
- Keep `sound.wav` and `galat.wav` in the repository directory or update their paths.
- The application asks for two ESP device IP addresses at startup:
  - `Keypad ESPIP` — keypad or door controller
  - `Other ESPIP` — lights and fan controller

For security, do not commit real API keys or private device addresses.

## Running

From the project directory:

```powershell
python Main.py
```

Enter the ESP IP addresses when prompted, wait for the assistant to begin listening, and say **“Cherry”**. After the wake response, speak a command.

## Example Commands

| Command | Action |
| --- | --- |
| `Cherry` | Wake the assistant |
| `what is the height of Mount Everest` | Ask WolframAlpha |
| `google search Python tutorials` | Search Google |
| `youtube search lo-fi music` | Search YouTube |
| `web github` | Open `github.com` |
| `youtube` | Open YouTube |
| `open chrome` | Attempt to open an application |
| `increase volume` | Increase system volume |
| `decrease volume` | Decrease system volume |
| `pause` / `play` / `continue` | Toggle media playback |
| `previous` / `next` | Change media track |
| `shutdown pc` | Shut down Windows |
| `restart the pc` | Restart Windows |
| `log off` | Log off the current Windows session |
| `turn on light` | Control a configured ESP light endpoint |
| `turn off switch` | Control a configured ESP fan/switch endpoint |
| `lock the door` | Call the keypad ESP lock endpoint |
| `unlock the door` | Call the keypad ESP unlock endpoint |
| `close` | Stop the assistant |

## ESP Device API

The project currently assumes HTTP endpoints in the following pattern:

```text
http://<Keypad ESPIP>/lock
http://<Keypad ESPIP>/unlock
http://<Other ESPIP>/servoON
http://<Other ESPIP>/servoOFF
http://<Other ESPIP>/homeLedON
http://<Other ESPIP>/homeLedOFF
http://<Other ESPIP>/extraLedON
http://<Other ESPIP>/extraLedOFF
http://<Other ESPIP>/irLedON
http://<Other ESPIP>/irLedOFF
```

ESP firmware must implement these routes. Device IP addresses and endpoint names may need to match the configuration in `Main.py`.

## Project Structure

```text
Main.py           Main voice-assistant implementation
requirements.txt  Python dependencies
test.py           Small ESP/network connectivity test
sound.wav         Wake notification sound
galat.wav         Error or alternate notification sound
icon.webp         Project icon
```

## Notes and Known Limitations

- The script is designed primarily for Windows and uses `sapi5` plus `os.system("cls")`.
- Speech recognition depends on Google's speech recognition service.
- WolframAlpha lookup requires a valid App ID.
- Several commands use hard-coded applications and games; these paths may not exist on other PCs.
- Hardware control calls use HTTP and should be used only on a trusted local network.
- Shutdown, restart, and media commands should be tested carefully.
- `Main.py` contains a hard-coded WolframAlpha App ID; rotate and replace it before public use.

## License

No license is currently specified in this repository. A license should be added before the project is reused or redistributed.