# RoomTrack – Room Rental Management System (Web)

🔗 **Live demo:** https://roomtrack-teal.vercel.app

RoomTrack helps landlords manage rooms, tenants, and payments, and lets tenants pay rent online. This repo is the **React + TypeScript web app**. It's part of a three-app system:

| Part | Repo | Stack |
|---|---|---|
| Web app | this repo | React, TypeScript, Supabase |
| Android app | [roomtrack-android](https://github.com/realteika/roomtrack-android) | Kotlin, MVP architecture |
| Backend API | [roomtrack-backend](https://github.com/realteika/roomtrack-backend) | Java Spring Boot, JWT, PostgreSQL |

## Features
- Multi-step tenant payment checkout (GCash, Maya, card, cash)
- Tenant assignment to rooms, backed by Supabase
- Supabase authentication and photo uploads
- Landlord dashboard for rooms, tenants, and payment records

## Screenshots
<!-- Add 2–3 screenshots: drag images into this file on GitHub to upload them -->

## Run locally
```bash
git clone https://github.com/realteika/roomtrack.git
cd roomtrack
npm install
```
Create a `.env` file:
```
REACT_APP_SUPABASE_URL=your_supabase_url
REACT_APP_SUPABASE_ANON_KEY=your_anon_key
```
Then run `npm start` and open http://localhost:3000.

## Author
Theodore Benjamin Narsico – BSIT, Cebu Institute of Technology – University
