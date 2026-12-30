# Campus Notification System — Course Repository

This repository contains the Campus Notification System project inside the `Campus-Evaluation-FS/` subfolder.

The application is a React frontend with an Express and MongoDB backend. Students can browse campus notices, filter by Placement, Result, and Event, view unread counts, mark notices as read, and delete notices.

## Project location

```text
1CD23IC013/
└── Campus-Evaluation-FS/
    ├── notification-app-be/
    ├── notification-app-fe/
    ├── logging-middleware/
    └── notification-system-design.md
```

## Run the application

### Backend

```bash
cd Campus-Evaluation-FS/notification-app-be
npm install
```

Create a `.env` file in that directory:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/campus-notifications
```

Start the API:

```bash
npm run dev
```

The API listens on `http://localhost:5000`. At startup it seeds example records if the database is empty. If the configured MongoDB connection cannot be reached, the backend uses a temporary in-memory MongoDB instance; data in that fallback is lost when the process stops.

### Frontend

Open a second terminal from the repository root:

```bash
cd Campus-Evaluation-FS/notification-app-fe
npm install
npm run dev
```

Vite prints the frontend URL (usually `http://localhost:5173`).

The frontend currently calls `http://localhost:5000`. Update `Campus-Evaluation-FS/notification-app-fe/src/api/notifications.js` if your backend uses a different URL.

## Main features

- React and Material UI notification interface.
- Filters for Placement, Result, Event, and All.
- Paginated notification list and unread count.
- Mark-as-read and delete actions.
- Express REST API backed by Mongoose/MongoDB.
- In-memory cache and request logging.

## API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | API health response |
| GET | `/notifications` | List and filter notifications |
| POST | `/notifications` | Create a notification |
| GET | `/notifications/unread` | Get unread notifications |
| GET | `/notifications/top?n=10` | Get priority-sorted notifications |
| PUT | `/notifications/:id/read` | Mark as read |
| DELETE | `/notifications/:id` | Delete a notification |

## Notes

- Sample records are for demonstration and may have historical dates; they are not live campus announcements.
- The in-memory response cache is process-local.
- The queue service is a simple in-memory batching demonstration, not a production message broker or real notification-delivery service.
- Do not commit your `.env` file or database credentials.

## Author

Darshan Gowda C.
