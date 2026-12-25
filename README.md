# OfflineRoute – Hybrid Offline Navigation System

OfflineRoute is a navigation application that allows users to download geographical regions beforehand and calculate routes without an active internet connection. It combines online data access with local storage and offline pathfinding.

## Problem Statement

Traditional navigation applications depend heavily on internet connectivity for accessing map data and calculating routes. This makes navigation difficult in areas with poor or unavailable network connections.

## Solution

OfflineRoute provides a hybrid online-offline navigation system. Users can download road network data and map tiles beforehand, store them locally, and calculate new routes without internet connectivity using locally stored data.

## Features

- **Interactive Navigation:** Map visualization, location detection, destination search and turn-by-turn directions.
- **Offline Maps:** Download geographical regions and store map tiles and road network data locally.
- **Offline Route Calculation:** Calculate new routes using A* pathfinding on locally stored road graphs.
- **Multiple Travel Modes:** Driving, cycling and walking.
- **Smart Caching:** IndexedDB storage with LRU-based cache management.
- **Connectivity Detection:** Detect network availability and handle connection failures.
- **Automatic Synchronization:** Queue offline actions and synchronize them when connectivity returns.
- **Network Monitoring:** Visualize HTTP caching, response times and simulated network conditions.

## Tech Stack

| Component | Technology |
|---|---|
| Frontend | React 19, Vite, JavaScript, Tailwind CSS |
| Maps | Leaflet, OpenStreetMap |
| Backend | Python, Flask, REST APIs |
| Database | SQLite |
| Offline Storage | IndexedDB |
| Routing Algorithms | A*, Dijkstra |

## Architecture

OfflineRoute follows a hybrid client-server and edge-computing architecture.

```text
             React + Leaflet
                    |
             Connectivity
               /       \
           ONLINE      OFFLINE
             |            |
        Flask APIs     IndexedDB
             |            |
         SQLite DB    Local A* Engine
             |            |
       Download Data  Route Calculation
               \        /
                \      /
              Synchronization
                     |
                Flask Backend
```

## Workflow

1. User downloads a geographical region while online.
2. Road network data and map tiles are stored in IndexedDB.
3. User selects a source and destination.
4. The application checks cached routes or calculates a new route using the local A* algorithm.
5. Offline actions are queued and synchronized when connectivity is restored.

## Computer Networks Concepts

| Concept | Implementation |
|---|---|
| HTTP Caching | ETags and Conditional GET requests using `If-None-Match` |
| HTTP Status Codes | `200 OK` and `304 Not Modified` responses |
| TCP | Three-way handshake concepts, latency and timeout simulation |
| Network Resilience | Handling intermittent connectivity and reconnection |
| DNS & HTTP Lifecycle | Simulated network timing breakdown |
| Edge Computing | Client-side route calculation without server communication |
| Client-Server Architecture | Communication through Flask REST APIs |
| CORS | Cross-origin request handling and HTTP headers |
| Network Simulation | Normal, Slow 3G, Flaky and Offline modes |

## Setup

**Prerequisites:** Python 3.9+, Node.js 18+ and npm.

```bash
# Clone repository
git clone https://github.com/Srivalli-Gedela/OfflineRoute.git

cd OfflineRoute

# Start the application
python run_app.py
```

Open `http://127.0.0.1:5000` in your browser.

## Future Improvements

- Expand offline map coverage to more geographical regions.
- Improve route optimization using real-time traffic data when online.
- Enhance synchronization and conflict resolution.
- Improve offline storage efficiency for larger road networks.
