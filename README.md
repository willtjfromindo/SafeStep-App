# SafeStep - Location Safety Tracking App

**SafeStep** is a comprehensive family location sharing and safety monitoring application that combines real-time location tracking with crime risk assessment. Built for families who want to stay connected and informed about safety in their neighborhoods.

## Overview

SafeStep helps families:
- **Track locations** of family members in real-time using Firebase
- **Assess safety** by visualizing recent crime data on interactive maps
- **Make informed decisions** about routes and destinations based on crime heatmaps
- **Stay connected** through a simple, intuitive interface

The application aggregates and visualizes crime data from official city APIs for San Francisco, New York City, and Los Angeles, providing up-to-date safety information overlaid on Google Maps. Crime data is automatically cached and refreshed every 24 hours to ensure fast performance while maintaining current information.

## Features

- **Real-time Location Tracking**: Share locations with family members
- **Crime Risk Assessment**: Get safety scores based on recent crime data
- **Multi-City Support**: Works with SF, NYC, and LA crime data
- **Interactive Maps**: Google Maps integration with heatmaps and crime pins
- **Family Management**: Create family groups and invite members
- **Demo Mode**: Test the app without authentication

## Project Structure

```
/
├── config/
│   └── cities.js          # City configurations (bounds, API endpoints)
├── public/
│   ├── styles/
│   │   └── main.css       # Extracted CSS styles
│   ├── scripts/           # JavaScript modules (to be created)
│   ├── assets/
│   │   └── logo.png
│   ├── index.html         # Main app page
│   ├── auth.html          # Login/signup page
│   └── join-family.html   # Family setup page
├── data/                  # Crime data cache (gitignored)
│   ├── sf/cache.json
│   ├── nyc/cache.json
│   └── la/cache.json
├── server.js              # Express server
├── package.json
└── .env                   # Environment variables (not in repo)
```

## Setup

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Configure Environment Variables**
   Create a `.env` file (no required variables for basic operation):
   ```
   # Optional: Add any environment variables here
   ```

3. **Start the Server**
   ```bash
   npm start
   ```

4. **Access the App**
   - Main app: http://localhost:3000
   - Login: http://localhost:3000/auth.html
   - Demo mode: Click "Skip Login" button

## Tech Stack

- **Backend**: Node.js, Express.js
- **Frontend**: HTML5, Tailwind CSS, Vanilla JavaScript
- **Database**: Firebase Realtime Database
- **Authentication**: Firebase Auth
- **Maps**: Google Maps API

## API Endpoints

- `GET /api/crime-data` - Fetch crime data for cities
- `GET /api/crimes-nearby` - Get crimes near a location

## Data Sources

- **San Francisco**: data.sfgov.org
- **New York City**: data.cityofnewyork.us
- **Los Angeles**: data.lacity.org

## Notes

- Crime data is cached for 24 hours
- Cache files are stored in `data/[city]/cache.json`
- Demo mode bypasses Firebase authentication
