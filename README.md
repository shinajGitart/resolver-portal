# Resolver – Internal Suggestion & Data Management Portal

Resolver is an internal tool designed to help employees submit
feedback, suggestions, and concerns to management in a structured way.

## Features
- Microsoft Entra SSO login
- Anonymous complaint submission
- Complaint severity classification
- Manager visibility controls
- Internal reporting dashboard

## Tech Stack
Frontend:
- React
- Tailwind CSS

Backend:
- FastAPI
- SQLModel
- PostgreSQL (Neon)

Infrastructure:
- Vercel (Serverless deployment)
- Microsoft Entra authentication

## Security
The full source code is private because this tool is used internally by a company.

This repository exists only for portfolio demonstration.

## Demo

Live deployment:
https://team-portal-tau.vercel.app

## Architecture

Users
 ->
React Frontend (Vercel)
 ->
FastAPI Backend (Serverless)
 ->
PostgreSQL Database (Neon)

## Author

Shinaj Ahammed
Cybersecurity Engineer
