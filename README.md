# Excuse Generator

A small command-line program that makes up silly random excuses.

## How to run it

You need Python 3 and nothing else. In a terminal, go to this folder and run:

```
python excusegenerator.py
```

On macOS or Linux, you may need `python3 excusegenerator.py`.

Press Enter to get an excuse. Type `q` and press Enter to quit.

## Example

```
A pigeon confiscated the budget during a fire drill.
```

## How it works

The program has four lists: subjects, actions, objects and reasons. It picks one random item from each list and joins them into a sentence. To add your own ideas, add them to the lists at the top of `excusegenerator.py`.
