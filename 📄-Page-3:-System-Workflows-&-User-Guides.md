# 👨‍💻 System Workflows & User Guides

This section provides a thorough operating manual detailing operational sequences for both general resort clients and whitelisted system administrators.

---

## 👤 1. Customer Operations Workflow

The client interactions are driven by an automated event listener located inside `src/app.py` routing payloads across reply buttons and localized inline callback triggers.

```text
[User /start] ──> Displays Main Menu Buttons
                      │
                      ├──> [🏨 Menu] ──> Inline Categories (Standard, Deluxe, VIP)
                      │                      │
                      │                      └──> Fetches available rooms + Room Photo
                      │
                      ├──> [Type Room Number] ──> Verifies vacancy & executes book_room()
                      │
                      ├──> [📦 My Booking] ──> JOIN queries active rooms under User ID
                      │
                      └──> [✅ Checkout] ──> Calculates totals & returns Invoice Text + KHQR Photo
Key Commands:
/start - Resets current text session and brings up user keyboards.

🏨 Menu - Invokes inline handlers fetching active categorized pricing listings.

✅ Checkout - Triggers processing logic summarizing active transaction accounts, dropping an automated payment QR asset.