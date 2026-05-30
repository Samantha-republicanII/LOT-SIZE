# Forex Position Size Calculator

A production-ready, web-based Forex Position Size Calculator with a Spring Boot backend and a modern, responsive HTML5/Tailwind CSS frontend.

## Features
- Calculate position size for GBPUSD, EURUSD, USDJPY, XAUUSD
- Inputs: Account Balance, Risk (%/$), Asset, Entry Price, Stop Loss
- Animated, premium dark-mode UI
- Responsive for mobile and desktop
- REST API backend with input validation

## Tech Stack
- Backend: Java 17+, Spring Boot
- Frontend: HTML5, Tailwind CSS (CDN), Vanilla JavaScript

## Quick Start
1. Build and run the backend (Java 17+ required)
2. Open `frontend/index.html` in your browser

---

## API
- POST `/api/calculate` with JSON body:
  - `accountBalance` (number)
  - `riskType` ("percent" or "cash")
  - `riskValue` (number)
  - `asset` ("GBPUSD", "EURUSD", "USDJPY", "XAUUSD")
  - `entryPrice` (number)
  - `stopLossPrice` (number)
- Returns: `{ riskAmount, pipDistance, lotSize }`
