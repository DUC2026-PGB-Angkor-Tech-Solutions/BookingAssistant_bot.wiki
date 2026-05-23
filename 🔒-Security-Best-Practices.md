⚠️ Critical Implementation Notice:

Telegram ID Spoofing Prevention: Never trust user context data derived client-side. Always intercept incoming update objects inside secure middleware checking fields against an internal database.

State Machines: Implement FSM (Finite State Machine) architectures to ensure users do not trigger broken sequential operations (e.g., trying to submit a payment slip without initializing a booking intent first).

Input Sanitization: Sanitize all parameters typed manually by users (like custom names or note text fields) before SQL processing to fully mitigate SQL Injection risks.