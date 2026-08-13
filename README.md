# TodoApp

A simple command-line Todo application built with Node.js. Tasks are stored
locally in a JSON file, so your list persists between runs.

## Features

- Add a task
- View all tasks
- Delete a task by number
- Tasks are saved to `task.json` and reloaded automatically next time you run the app

## Requirements

- [Node.js](https://nodejs.org/) (v14 or later recommended, since the project uses ES modules)

## Getting started

```bash
npm install
npm start
```

`npm start` runs `node Todo.js`, which launches the interactive menu.

## Usage

Once running, you'll see a menu:

```
========= Todo Application =========

1. Add Task
2. View Task
3. Delete Task
4. Exit

Choose an option:
```

- **1 (Add Task):** prompts for task text and saves it.
- **2 (View Task):** lists all saved tasks with their number.
- **3 (Delete Task):** lists tasks, then prompts for the number of the task to remove.
- **4 (Exit):** closes the application.

## Data storage

Tasks are stored in `task.json` in the project root as a JSON array of
objects: `{ "task": "...", "done": false }`. The file is created
automatically on first run if it doesn't already exist.

## Project structure

```
TodoApp-main/
  Todo.js        Main CLI application
  task.json      Local task storage (auto-generated)
  package.json   Project metadata and scripts
```
