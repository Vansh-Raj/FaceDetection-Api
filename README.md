# Real-Time Face Detection Video Streaming System

This project is a containerized backend API and frontend application that processes a video feed to detect faces in real-time. It draws an axis-aligned minimal bounding box (Region of Interest, ROI) around the detected face *without* using the OpenCV library, and stores the ROI data in a PostgreSQL database.

## Architecture

- **Frontend**: React.js (Vite) with a sleek dark UI. Captures webcam feed and sends it via WebSockets.
- **Backend**: FastAPI (Python) application handling real-time WebSockets and REST API requests.
- **Database**: PostgreSQL storing ROI coordinates.
- **Face Detection**: MediaPipe for detection, Pillow for drawing bounding boxes (No OpenCV).
- **Containerization**: Docker Compose for orchestrating all services.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

## Quick Start (Under 5 Minutes)

1. **Clone the repository** (or navigate to this directory).
2. **Run Docker Compose**:
   ```bash
   docker-compose up --build
   ```
3. **Access the Application**:
   - Open your browser and go to: `http://localhost:3000`
   - You will be prompted to allow camera access.
   - Click "Start Camera" to begin streaming. The backend will process the feed and return the feed with a red bounding box around the detected face.
   - The ROI data will populate in the table below the video feeds.

## Endpoints

1. `WS /ws/feed-in`: Receives base64-encoded video frames from the frontend.
2. `WS /ws/feed-out`: Broadcasts the processed video frames (with drawn ROI) to connected clients.
3. `GET /api/roi`: Returns the paginated/latest ROI data stored in the database.

## Technologies Used

- Python 3.10
- FastAPI & WebSockets
- PostgreSQL & SQLAlchemy
- MediaPipe (Face Detection)
- Pillow (Image Processing)
- React.js & Vite
- Docker & Docker Compose
