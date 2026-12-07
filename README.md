# True/False Quiz Game

A True/False quiz game built with Python. It started as a terminal game and now has a graphical interface made with "tkinter". Questions
are fetched from an online API using the "requests" module.

## Features

- Graphical interface with True and False buttons
- Questions loaded from an API, so they are different each time
- Score tracking as you play

## Requirements

- Python 3.x
- requests

Install the dependency:

    pip install requests

## How to run

1. Clone the repo:

       git clone [your repo link]

2. Go into the folder and run:

       python main.py

## Project structure

- `main.py` - starts the game
- `ui.py` - tkinter interface
- `quiz_brain.py` - game logic and score
- `data.py` - fetches the questions

## Built with

- Python
- tkinter
- requests
