# AGV Simulation & Monitoring System

A small simulation project to model Automated Guided Vehicle (AGV) behaviour and monitoring in a warehouse-style environment.  
Built with a C#/.NET backend and a React frontend to demonstrate state machines, device simulation, and a simple monitoring dashboard.

> This project is part of my learning journey transitioning into industrial automation software engineering (C#, .NET, state machines, device simulation).

---

## Tech Stack

- **Backend:** C#, .NET 8, ASP.NET Core Minimal API
- **Frontend:** React, TypeScript, Vite (or Next.js – choose what you actually use)
- **Data:** In-memory data structures (no database, state resets on restart)

---

## Core Features

- Simulates multiple AGVs with a simple **finite state machine**:
  - `Idle → MovingToPickup → Loading → MovingToDropoff → Unloading → Idle`
  - `Error` state when certain conditions are met (e.g. low battery)
- C# backend:
  - Holds AGV state in memory
  - Periodically updates AGV state in a background loop when simulation is running
  - Exposes HTTP APIs for the frontend to read AGV status and start/stop the simulation
- React dashboard:
  - Periodically polls the backend to fetch latest AGV status
  - Displays AGV ID, state, battery level, and current task
  - Simple control panel to start/stop the simulation (and optionally reset AGVs)

---

## System Architecture

High-level overview:

- **Simulation Engine (C#)**  
  - Maintains an in-memory list of AGVs  
  - Uses a timer/background task to advance each AGV through its states  
  - Applies simple business rules for state transitions and battery drain  

- **Web API Layer (C# ASP.NET Core)**  
  - `GET /api/agvs` – returns current status of all AGVs  
  - `POST /api/simulation/start` – starts the simulation loop  
  - `POST /api/simulation/stop` – stops the simulation loop  
  - (Optional) `POST /api/agvs/{id}/reset` – reset a single AGV to `Idle`

- **Monitoring UI (React)**  
  - Calls the API every 1–2 seconds to fetch AGV status  
  - Renders a simple dashboard (table or cards) with AGV status  
  - Provides buttons to start/stop the simulation  

This mimics a very simplified **device-to-host** pattern often used between field devices (AGVs/PLCs) and higher-level monitoring systems.

---

## Project Structure

```bash
agv-simulator/
  backend/
    AGV.Simulator.Api.csproj
    Program.cs
    Models/
      Agv.cs
      AgvState.cs
    Services/
      AgvSimulationService.cs
  frontend/
    package.json
    src/
      main.tsx
      App.tsx
      components/
        AgvList.tsx
        AgvCard.tsx
        ControlPanel.tsx
