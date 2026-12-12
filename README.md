# Typewriter

A small Python console application for practicing typing with custom text. The user enters or pastes a passage, and matching key presses remove characters from the remaining text.

## Stack

Python · keyboard

## Usage

```bash
python -m pip install keyboard
python main.py
```

Enter a passage when prompted and type its characters in order. The program prints the remaining text after matching input. The `keyboard` library uses a system-wide keyboard hook; use the application only during your own typing practice. Permissions and support vary by operating system.

## Status

Original personal project. Python syntax has been checked, but interactive keyboard handling has not been tested for this release. The current implementation registers a callback and also handles key-down events directly, which can process a key twice. Escape exits the inner loop but does not stop the outer loop. These are known issues in the initial snapshot.

Possible improvements include a single input handler, clean shutdown, support for spaces and punctuation, a timer, words per minute and typing accuracy.
