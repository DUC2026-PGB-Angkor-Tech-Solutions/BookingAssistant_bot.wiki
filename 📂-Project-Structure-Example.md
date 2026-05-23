bot/
├── config/             # Environment configurations & API tokens
├── database/           # Connection drivers, schemas, and migrations
├── middlewares/        # RBAC (Role-Based Access Control) authentication gatekeepers
├── handlers/           # Event processors split by role architecture
│   ├── admin.js        # Processing logic for admin command groups
│   ├── staff.js        # Processing logic for operations teams
│   └── user.js         # Client-facing flows and response trees
├── models/             # Database entity schemas (User, Room, Booking, Payment)
├── utils/              # FSM configurations, calculations, and formatters
└── app.js              # Bot entrypoint initialization script