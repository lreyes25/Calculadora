# Gemini Project Context: Calculadora

This document provides context and instructions for AI agents working on the **Calculadora** project.

## Project Overview

**Calculadora** is a modern, responsive calculator application built with **React** and **Vite**, styled with **Vanilla CSS**.

- **Frontend Framework:** React 18
- **Build Tool:** Vite
- **Styling:** Vanilla CSS (Dark Theme)

## Building and Running

- **Development Mode:** `npm run dev` (Starts the Vite development server)
- **Production Build:** `npm run build` (Outputs to `dist/`)
- **Preview Build:** `npm run preview` (Previews the production build locally)

## Project Structure

- `src/App.jsx`: Main calculator logic and component.
- `src/App.css`: Calculator-specific styling.
- `src/main.jsx`: React application entry point.
- `index.html`: Main HTML template.
- `vite.config.js`: Vite configuration.

## Development Conventions

- **State Management:** Uses React's `useState` for handling inputs and calculations.
- **Styling:** Prefers Vanilla CSS with CSS variables and flex/grid layouts.
- **Logic:** Calculation logic uses a functional approach for processing the equation string.
