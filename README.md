# Workflow Designer (React Flow)

## Overview

This project is a visual workflow designer built using React Flow. It allows users to create, connect, and edit nodes to simulate workflows in an interactive canvas.

---

## Features

* Add multiple node types (Task, Approval, End)
* Drag and reposition nodes
* Connect nodes with edges
* Click on nodes to edit their properties
* Real-time label updates
* Basic workflow simulation (logs nodes and edges)

---

## Tech Stack

* React (Frontend framework)
* React Flow (Graph visualization library)
* JavaScript (State management)

---

## How to Run the Project

1. Install dependencies:
   npm install

2. Start the development server:
   npm run dev

3. Open in browser:
   http://localhost:5173/

---

## Project Structure

* Canvas.jsx → Main workflow logic and UI
* App.jsx → Entry point rendering the canvas

---

## Architecture

* Nodes and edges are managed using React Flow hooks (`useNodesState`, `useEdgesState`)
* State-driven updates ensure dynamic UI behavior
* Separation of concerns between UI and logic

---

## What I Focused On

* Clean and functional implementation
* Proper state management
* Core workflow functionality over UI complexity

---

## Future Improvements

* Workflow validation (Start → End enforcement)
* Save and load workflows
* Backend integration
* Enhanced UI/UX

---

## Author

Sneha Goswami
