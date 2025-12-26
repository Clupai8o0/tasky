# Tasky

Local task-tracking demos with a C++ CLI and a Node/Express JSON API.

## What it does
- Provides a terminal-based task manager with user accounts, task CRUD, and filtering/sorting.
- Exposes a lightweight HTTP API for reading and writing task/user data stored in JSON.
- Includes C++ API client examples that call the server endpoints using libcurl.

## Key features
- **CLI app (C++/SplashKit)**: login/register, add/update/delete tasks, view by status/priority/date.
- **Local persistence**: tasks and users stored in JSON files on disk.
- **API server (Node/Express)**: `GET /`, `GET /get-data`, `POST /save-data`.
- **Client demos (C++/libcurl)**: example GET/POST requests against server URLs.
- **Sample data**: pre-populated `data.json` files for local testing.

## Tech stack
- C++ (SplashKit, libcurl)
- Node.js (Express, nodemon)
- JSON (file-based storage)

## Architecture overview
Two standalone demos live side by side: a C++ CLI and a Node/Express API. The API clients in `tasky/` show how a C++ program can call the server endpoints.

```
tasky/ (C++ CLI) ----> local JSON file
tasky/ (C++ API clients) ----> HTTP ----> tasky-server/ (Express API) ----> api/data.json
```

## Getting started (local)

### Prerequisites
- Node.js and npm (for the API server).
- C++ compiler with SplashKit and libcurl available (for the CLI and C++ client demos).

### Install
```bash
cd tasky-server
npm install
```

### Environment variables
No environment variables are referenced in the repository.

### Run the API server
```bash
cd tasky-server
npm run start
```

### Build/run the C++ CLI
From `tasky/`, the source file includes a compile hint:
```bash
clang++ tasky.cpp -o tasky -lstdc++fs -l SplashKit && ./tasky
```

## Usage

### CLI flow (local JSON)
1. Run the CLI and log in or register.
2. Add tasks, view by status/priority/date, or edit/delete tasks.
3. Exit to persist changes to `data.json`.

### API flow (server JSON)
- `GET /` returns a hello string.
- `GET /get-data` returns the stored tasks/users from `tasky-server/api/data.json`.
- `POST /save-data` replaces the stored tasks/users with the request body.

Example (local server):
```bash
curl http://localhost:3000/get-data
```

## Testing / Quality
No test, lint, or format scripts are defined in the repository.

## Deployment
No deployment instructions are included.
