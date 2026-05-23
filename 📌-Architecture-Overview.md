The system architecture utilizes a Telegram Bot interface connected to a central backend engine, executing actions dynamically based on user roles and state tracking.

                    ┌───────────────┐
                    │  Telegram UI  │
                    └───────┬───────┘
                            │ (Webhook / Polling)
                            ▼
                    ┌───────────────┐
                    │  Bot Backend  │ ─── (Telegraf / aiogram)
                    └───────┬───────┘
                            │
            ┌───────────────┼───────────────┐
            ▼               ▼               ▼
     ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
     │  User Flow  │ │ Staff Flow  │ │ Admin Flow  │
     └─────────────┘ └─────────────┘ └─────────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │   Database    │ ─── (MySQL / PostgreSQL)
                    └───────────────┘