# Food Vision - Pizza, Steak, or Sushi?

A Gradio web app that classifies a food photo as **pizza**, **steak**, or **sushi** using a fine-tuned EfficientNet-B2 model. It runs on your own computer, and you can deploy it to [Render](https://render.com).

## How it works

- `model.py` builds an EfficientNet-B2 with a 3-class classifier head. It doesn't download any pretrained weights, because `effnetb2.pth` already holds all of them.
- `app.py` loads the trained weights from `effnetb2.pth` and wraps the model in a Gradio `Interface`. For each photo, it shows the probability of each class and how long the prediction took.
- `examples/` holds sample images (pizza, steak, sushi) that appear in the app for quick testing.

## Running locally

### Step 1: Install Python 3.12

This project needs **Python 3.10 to 3.13**, and we recommend **3.12**. Newer versions such as 3.14 **won't work**: `pip` can't find a `torch==2.8.0` build for them.

**Check what you already have.** Open a terminal (PowerShell on Windows, Terminal on macOS/Linux) and run:

```powershell
# Windows: list every Python installed
py -0p
```

```bash
# macOS / Linux
python3.12 --version
```

If you see 3.12 in the list (or `Python 3.12.x` is printed), skip to Step 2.

**Install it if it's missing:**

- **Windows:** Download the Python 3.12 installer from [python.org/downloads](https://www.python.org/downloads/). In the first installer screen, tick **"Add python.exe to PATH"**, then click **Install Now**. You can keep a newer Python installed alongside it, because the `py` launcher lets you choose the version.
- **macOS:** Use the python.org installer, or run `brew install python@3.12` if you use Homebrew.
- **Linux (Ubuntu/Debian):** Run `sudo apt install python3.12 python3.12-venv`.

Close and reopen your terminal after installing, then run the check again.

### Step 2: Get the project code

```bash
git clone https://github.com/dsmlcontentteam-beep/Food-Vision.git
cd Food-Vision
```

No Git? On the GitHub page, click **Code → Download ZIP**, extract it, and open a terminal inside the extracted `Food-Vision` folder.

### Step 3: Create a virtual environment

A virtual environment (venv) is a private folder of packages for this project. It keeps them separate from your other projects.

```powershell
# Windows
py -3.12 -m venv .venv
```

```bash
# macOS / Linux
python3.12 -m venv .venv
```

> Always include the version (`-3.12` or `python3.12`). Plain `py -m venv .venv` uses your newest Python, which may be 3.14, and the install will fail.

This creates a `.venv` folder inside the project. You only need to do this once.

### Step 4: Activate the virtual environment

```powershell
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
```

```bat
:: Windows (Command Prompt)
.venv\Scripts\activate.bat
```

```bash
# macOS / Linux
source .venv/bin/activate
```

Once it's active, your prompt starts with `(.venv)`. Confirm the version:

```bash
python --version
```

It should print `Python 3.12.x`. Activate the environment again every time you open a new terminal.

### Step 5: Install the dependencies

```bash
pip install -r requirements.txt
```

This installs PyTorch (CPU version), torchvision and Gradio. PyTorch alone is several hundred MB, so the first install can take a few minutes.

### Step 6: Run the app

```bash
python app.py
```

When the terminal shows this line, the app is ready:

```
* Running on local URL:  http://127.0.0.1:7860
```

Open **http://127.0.0.1:7860** (or **http://localhost:7860**) in your browser. Upload a food photo, or click one of the example images.

### Step 7: Stop the app

Press `Ctrl+C` in the terminal. To leave the virtual environment, run `deactivate`.

### Next time

You don't need to repeat Steps 1–5. Open a terminal in the project folder and run:

```powershell
.venv\Scripts\Activate.ps1   # macOS/Linux: source .venv/bin/activate
python app.py
```

## Troubleshooting

| Problem | Fix |
|---|---|
| `Could not find a version that satisfies the requirement torch==2.8.0` | Your venv uses a Python version that's too new. Check with `python --version`. Run `deactivate`, delete the `.venv` folder, and redo Step 3 with `py -3.12` (Windows) or `python3.12` (macOS/Linux). |
| `python --version` shows the wrong version inside `(.venv)` | Running `py -m venv .venv` again (without `-3.12`) rebuilds the venv with your default Python. Delete `.venv` and redo Steps 3–5. |
| PowerShell says `running scripts is disabled on this system` | Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once, answer `Y`, then activate again. |
| `ImportError: DLL load failed ... An Application Control policy has blocked this file` | Windows Smart App Control is blocking a package's DLL. `requirements.txt` already pins `pandas<3` to avoid the known case. If the error names another package, ask your instructor; don't turn off Smart App Control without checking first. |
| Browser shows `ERR_ADDRESS_INVALID` for `http://0.0.0.0:7860` | `0.0.0.0` isn't an address you can open. Use `http://127.0.0.1:7860` or `http://localhost:7860`. |
| App starts on `7861` instead of `7860` | Another copy of the app is already running on 7860. Stop it with `Ctrl+C` in its terminal, or open the new port that's printed. |
| `pip` or `python` is not recognized | Python isn't on your PATH. Reinstall Python and tick **"Add python.exe to PATH"** (Windows), then reopen the terminal. |

## Deploying to Render

This repo includes a `render.yaml` blueprint. Connect the repo in the Render dashboard, and Render will:

1. Install dependencies with `pip install -r requirements.txt` (on Python 3.11)
2. Start the app with `python app.py`

Render sets the `PORT` environment variable automatically. When `PORT` is set, `app.py` listens on `0.0.0.0` at that port so Render can reach it. Without it, the app runs locally on `127.0.0.1:7860`.

## Project structure

```
app.py              Gradio app entry point
model.py            EfficientNet-B2 model builder
effnetb2.pth        Trained model weights
examples/           Sample images for the UI
requirements.txt    Python dependencies
render.yaml         Render deployment config
```
