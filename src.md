# MarketPulse — Source Structure and Module Guide

This is a proposed source-code organization for the MarketPulse MERN application. It is a planning guide, not implemented application code. Adjust it to the actual repository as development proceeds.

## Suggested repository layout

```text
MarketPulse/
├── client/
│   └── src/
│       ├── assets/
│       ├── components/
│       ├── layouts/
│       ├── pages/
│       │   ├── Dashboard/
│       │   ├── Companies/
│       │   ├── Contacts/
│       │   ├── Leads/
│       │   ├── Activities/
│       │   ├── Campaigns/
│       │   ├── Tasks/
│       │   └── Auth/
│       ├── services/
│       ├── context/
│       ├── hooks/
│       ├── routes/
│       ├── utils/
│       ├── App.jsx
│       └── main.jsx
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── sockets/
│   ├── utils/
│   └── server.js
├── docs/
│   ├── API.md
│   ├── DATABASE.md
│   └── ER-DIAGRAM.md
├── .env.example
├── .gitignore
├── README.md
├── IMPLEMENTATION_PLAN.md
└── src.md
```

## Frontend module responsibilities

| Module | Responsibility |
|---|---|
| Auth | Registration, login, session handling and protected navigation |
| Dashboard | Database-backed metrics and required charts |
| Companies | Company account CRUD |
| Contacts | Contact management and company associations |
| Leads | Opportunities, statuses and sales representative assignment |
| Activities | Recorded website visits and interactions |
| Campaigns | Campaign creation and target-company selection |
| Tasks | Follow-up task creation, assignment and completion |
| Notifications | User notifications and read state |
| Shared components | Reusable forms, tables, cards, navigation and feedback states |

Frontend route visibility is not a substitute for backend authorization. The server must enforce permissions for protected operations.

## Backend module responsibilities

| Module | Responsibility |
|---|---|
| Auth | Registration, login and token operations |
| User model | User identity, role and password hash |
| Company | Company account CRUD |
| Contact | Contact CRUD and company association |
| Lead | Lead CRUD, assignment and status |
| Activity | Record and retrieve engagement events |
| Intent scoring service | Calculate scores from documented activity signals |
| Campaign | Campaign CRUD, targeting and status |
| Task | Follow-up task lifecycle |
| Notification service | Create and retrieve notifications |
| Analytics | Aggregate persisted data for dashboard metrics |
| Socket layer | Real-time notification events |

## Initial data relationships

- A company can have multiple contacts.
- A company can be associated with multiple leads and activities.
- A lead can be assigned to a sales representative.
- A campaign can target multiple companies and may be associated with campaign engagement.
- A task can be assigned to a user and linked to a company or lead where appropriate.
- A notification belongs to its recipient user.

Confirm exact schema fields, cardinality, indexes and deletion behaviour during database design.

## API route groups

These are proposed resource groups, not a claim that endpoints already exist:

- `/api/auth`
- `/api/users`
- `/api/companies`
- `/api/contacts`
- `/api/leads`
- `/api/activities`
- `/api/campaigns`
- `/api/tasks`
- `/api/notifications`
- `/api/analytics`

Document each implemented endpoint with its HTTP method, request fields, response shape, validation rules and required role in `docs/API.md`.

## Security and configuration

- Hash passwords; never store plaintext passwords.
- Verify JWTs in protected backend middleware.
- Check role permissions on the server for every restricted action.
- Validate and sanitize incoming data.
- Keep secrets in environment variables.
- Commit only safe placeholder names in `.env.example`.
- Keep real `.env` files, credentials, tokens and database connection strings out of Git.
- Return safe error messages without exposing secrets or stack traces to clients.

## Testing notes

Use Postman to verify authentication, authorization, CRUD operations, activity capture, intent scoring, campaigns, analytics, tasks and notifications. Test invalid input and failed requests, and verify that React presents appropriate error and loading states.

## Implementation status

All items in this file describe the proposed structure and responsibilities. Update this guide only when corresponding code has actually been implemented and tested.
