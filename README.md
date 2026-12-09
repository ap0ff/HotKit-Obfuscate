# HotKit Obfuscate

HotKit makes a compressed Python wrapper for another `.py` file.

## Run it on Windows

1. Install Python from [python.org/downloads](https://www.python.org/downloads/). During setup, check **Add python.exe to PATH**.
2. On GitHub, click **Code → Download ZIP**. Extract the ZIP.
3. Open the `HotKit-Obfuscate` folder and double-click **`run.bat`**. The first launch needs an internet connection to install the required package.
4. In HotKit, choose your `.py` file, choose where to save the copy, then click **Create obfuscated copy**.

That is all. You do not need to type commands or install packages yourself. If Windows asks which app to use for `.bat` files, choose **Windows Command Processor**.

## Important

This is basic obfuscation, not encryption. It cannot protect passwords or API keys. The generated file runs the original program, so only process and run code you trust. Keep the original file too.

## If it does not start

- Make sure Python is installed and **Add python.exe to PATH** was checked.
- Reopen `run.bat` while connected to the internet so it can install its package.
- If it still fails, open `run.bat` again and read the message in the black window.
