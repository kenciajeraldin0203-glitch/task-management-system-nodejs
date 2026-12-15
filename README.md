# Task Management System

A complete REST API for creating and managing tasks using Node.js, Express.js, MongoDB, and Mongoose.

## Features

- Full task CRUD operations
- Status, priority, category, and title search filters
- Latest, oldest, and due-date sorting
- Pagination
- Task summary and overdue-task endpoints
- Request and Mongoose validation
- Centralized 400, 404, and 500-style error responses
- Postman collection with CRUD and error examples

## Requirements

- Node.js 18 or later
- npm
- MongoDB Community Server or MongoDB Atlas

## Setup

```bash
npm install
cp .env.example .env
npm run dev
```

For Windows PowerShell, use:

```powershell
Copy-Item .env.example .env
npm run dev
```

Set `MONGO_URI` in `.env`:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/task_management
```

The API runs at `http://localhost:5000`.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Health check |
| POST | `/api/tasks` | Create a task |
| GET | `/api/tasks` | List/filter/search/sort/paginate tasks |
| GET | `/api/tasks/:id` | Get one task |
| PATCH | `/api/tasks/:id` | Update a task |
| DELETE | `/api/tasks/:id` | Delete a task |
| GET | `/api/tasks/stats` | Count tasks by status |
| GET | `/api/tasks/overdue` | List unfinished overdue tasks |

### Query parameters

- `status`: `Pending`, `In Progress`, `Completed`
- `priority`: `Low`, `Medium`, `High`
- `category`: `Personal`, `Work`, `Study`, `Other`
- `search`: case-insensitive title search
- `sort`: `latest`, `oldest`, `dueDate`, `-dueDate`
- `page`: positive page number
- `limit`: 1–100 records per page

Example:

```text
GET /api/tasks?status=Pending&priority=High&sort=dueDate&page=1&limit=10
```

### Create task example

```json
{
  "title": "Complete Node.js Assignment",
  "description": "Build and test a REST API using Express",
  "status": "Pending",
  "priority": "High",
  "category": "Study",
  "dueDate": "2026-12-20"
}
```

## Postman

Import `postman/Task_Management_API.postman_collection.json`. The collection includes CRUD operations, filters, sorting, pagination, summary, overdue tasks, and error cases.

## Deployment

1. Create a MongoDB Atlas cluster and database user.
2. Allow network access from `0.0.0.0/0` if your host requires it.
3. Copy the Atlas connection string into `MONGO_URI`.
4. Deploy to Render as a Web Service:
   - Build command: `npm install`
   - Start command: `npm start`
   - Environment: `MONGO_URI=<your connection string>` and `NODE_ENV=production`
5. Update the README live URL and Postman `baseUrl` variable after deployment.

## GitHub

```bash
git init
git add .
git commit -m "Complete Task Management REST API"
git branch -M main
git remote add origin https://github.com/<username>/<repository>.git
git push -u origin main
```

## Project Structure

```text
config/        MongoDB connection
db.js          Database configuration
controllers/   Request handlers
middleware/    Validation and error handling
models/        Mongoose task schema
routes/        Express routes
postman/       Postman collection
server.js      Application entry point
```

## AI Usage

AI assistance was used to scaffold and review the project, refine validation and error handling, and prepare documentation. The project should be reviewed and tested locally before submission or deployment.
