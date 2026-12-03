# My Task Board

A responsive, single-page task board built with semantic HTML, CSS, and vanilla JavaScript. Organize work by status, add task details, and update or remove tasks from a compact board designed for desktop and mobile screens.

![My Task Board preview](./thumbnail.jpg)

## Features

- View tasks in To Do, In Progress, Completed, and Won’t Do categories.
- Expand status categories to see their tasks.
- Add tasks with a title, description, and status.
- Edit task details, change a task’s status, or delete it.
- Rename the board title.
- Responsive layout with keyboard-accessible controls and a reduced-motion preference.

Task changes are held in memory and reset when the page is refreshed.

## Getting started

This project has no build step or package dependencies.

1. Clone or download this repository.
2. Open `index.html` in a browser, or serve the project directory with a local static web server.

The interface uses the Poppins font from Google Fonts when it is available and falls back to a system sans-serif font otherwise.

## Usage

- Select **Add new task** to create a task.
- Select a status heading to expand or collapse that category.
- Select a task’s title or description to edit it. Use the form to change its status or delete it.
- On desktop, task controls are also available when you hover over a task.
- Select the pencil beside the board title to rename the board.

## Built with

- HTML5
- CSS (custom properties, Grid, Flexbox, and responsive media queries)
- Vanilla JavaScript

## Project structure

```text
.
├── index.html             # Application markup, styles, and behavior
├── resources/             # Logo, status icons, and favicon
├── design/                # Desktop and mobile reference designs
└── thumbnail.jpg          # Project preview
```

## Challenge

Created as a solution to the [My Task Board challenge](https://devchallenges.io/challenge/my-task-board-app) by [devChallenges.io](https://devchallenges.io/).
