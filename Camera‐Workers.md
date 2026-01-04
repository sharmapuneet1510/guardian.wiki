# Camera Workers

Each camera in GUARDIAN runs in an isolated worker to ensure
fault tolerance, restartability, and performance isolation.

## Components
- CameraRegistry
- CameraManager
- CameraWorker

## Responsibilities
- Frame capture (USB / RTSP / IP)
- Health monitoring
- Frame throttling
- Event emission to central bus

## Design Principles
- One camera = one worker
- No shared state between workers
- Automatic restart on failure