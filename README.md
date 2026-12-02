# Task Master: Vue.js Task Manager

A full-stack task manager with a **Vue 3** front end and a **C# ASP.NET Core** REST API. You can add tasks with a priority, update their title and status, sort them by date, and delete them.

I built this project to learn Vue, connecting it to a back end I wrote myself.

## Features

- **Add tasks** with a title and a Low, Medium, or High priority
- **Update tasks** in a pop-up editor to change the title or status (To Do, In Progress, Done)
- **Delete tasks**
- **Sort** the list by newest or oldest
- **Completed tasks** are shown with a strikethrough
- **Error pop-ups** when the API can't be reached or a request fails
- **REST API** with full create, read, update, and delete (CRUD) support

## Tech Stack

| Area | Technology |
|---|---|
| Front end | Vue 3 (Composition API, `<script setup>`), Vite |
| HTTP client | Axios |
| Back end | C# / ASP.NET Core Web API (.NET 8) |
| Storage | In-memory list on the server (see Known Limitations) |

## Project Structure

```
frontend/
  src/
    App.vue                  Root component
    components/TaskList.vue  Task list, add form, sort, edit pop-up, and error pop-up
    services/api.js          Axios instance pointed at the back-end API
    assets/homepage.css      App styles
backend/
  Program.cs                 App setup and CORS policy for the Vue dev server
  HelloControllers.cs        TasksController with the API endpoints
  TaskItem.cs                Task model (id, title, status, priority, created date)
```

## API Endpoints

Base URL: `http://localhost:5052/api`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/tasks` | List all tasks |
| POST | `/tasks` | Create a task (`title`, `priority`) |
| PUT | `/tasks/{id}` | Update a task's title and status |
| DELETE | `/tasks/{id}` | Delete a task |

Status values are `0` = To Do, `1` = In Progress, `2` = Done. Priority values are `0` = Low, `1` = Medium, `2` = High.

## Running Locally

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Node.js](https://nodejs.org/) 20.19+ or 22.12+

### 1. Start the back end

```
cd backend
dotnet run
```

The API listens on `http://localhost:5052`.

### 2. Start the front end

In a second terminal:

```
cd frontend
npm install
npm run dev
```

Open the local URL Vite prints (usually `http://localhost:5173`).

The back end's CORS policy only allows requests from `http://localhost:5173`, so if Vite starts on a different port, update the origin in `backend/Program.cs`.

## Known Limitations

- Tasks are stored in memory on the server, so they're cleared whenever the back end restarts.
- Priority can be set when a task is created, but not changed afterward.
