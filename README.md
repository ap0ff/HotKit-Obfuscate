# HotKit Obfuscate

A small Windows-friendly desktop tool that wraps a Python file in a compressed loader. The generated file can be run with Python and will execute the original program.

> **Important:** This is simple obfuscation, not encryption. Anyone with the generated file can recover the source. Do not use it to hide passwords, API keys, or other secrets. Running the generated file runs the original program, so only use it with code you trust.

## 1. Install Python

1. Download Python 3.10 or newer from [python.org/downloads](https://www.python.org/downloads/).
2. Run the installer. On the first screen, check **Add python.exe to PATH**, then choose **Install Now**.
3. Open a new PowerShell window and check the installation:

   ```powershell
   py --version
   ```

   You should see Python 3.10 or a newer version. If the `py` command is unavailable, try `python --version`.

## 2. Download HotKit

On the GitHub page, choose **Code → Download ZIP**, then extract the ZIP file. Open the extracted `HotKit-Obfuscate` folder in File Explorer. Click the address bar, type `powershell`, and press Enter to open a terminal in that folder.

## 3. Install the required package

Copy these commands into PowerShell:

```powershell
py -m venv .venv
\.venv\Scripts\python.exe -m pip install --upgrade pip
\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Using the environment's Python directly avoids changing PowerShell's script settings.

## 4. Start the app

From the same folder, run:

```powershell
\.venv\Scripts\python.exe main.py
```

## 5. Create an obfuscated copy

1. Click **Browse…** and select the `.py` file you want to process.
2. HotKit suggests a new output filename ending in `_obfuscated.py`. Choose another location with **Save as…** if you want.
3. Click **Create obfuscated copy**.
4. The generated file is saved at the output path shown in the app. Run it with `py path\to\your_file_obfuscated.py`.

Keep your original file. The output is a wrapper that reconstructs and executes the selected source; it does not turn a Python program into a standalone app.

## Troubleshooting

- **`py` is not recognized:** install Python from python.org and reopen PowerShell. You can try `python` instead of `py` in the commands.
- **`No module named PyQt5`:** install the dependencies again with `.\.venv\Scripts\python.exe -m pip install -r requirements.txt`.
- **The app opens and closes immediately:** run it from PowerShell with `py main.py` so any error remains visible.

## Project files

- `main.py` — desktop application
- `requirements.txt` — Python package required by the app
