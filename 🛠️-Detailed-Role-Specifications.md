1. User Role (Guest Interface)
Designed around simplicity and conversion, allowing users to browse and book rooms using Telegram's Inline Keyboards.

Key Features & Workflows
Instant Onboarding: Automatic account matching via Telegram user context. Phone verification using Telegram's native contact sharing button.

Interactive Booking: Interactive date picker and room carousel layout.

Inline Payment Submission: Users upload their payment screenshots directly into the chat window.

[ User /start ] ➔ [ Browse Rooms ] ➔ [ Select Dates ] ➔ [ Upload Slip ] ➔ [ Awaiting Approval Notification ]
Core Command Reference
/start - Initialize bot, check profile status, or trigger account creation.

/rooms - View interactive list of room types with real-time availability.

/book - Launch step-by-step booking configuration wizard.

/history - View active reservations, past trips, and payment statuses.

/cancel - Request cancellation of an upcoming reservation.

/profile - View contact information and loyalty program status.

2. Staff Role (Operations Interface)
Enables resort front-desk and housekeeping teams to process updates instantly via their mobile devices.

Key Features & Workflows
Real-time Notifications: Staff instantly receive a structured card notification when a user submits a booking.

Inline Processing: One-click [Approve ✅] or [Reject ❌] actions directly attached to the incoming notification message.

Housekeeping Control: Simple commands to toggle room states between ready, occupied, or maintenance.

[ Receive New Booking Alert ] ➔ [ Review Payment Slip ] ➔ [ Click "Approve" Inline Button ] ➔ [ Room Auto-Allocated ]
Core Command Reference
/bookings - View all pending validations and active arrivals for the day.

/verify [booking_id] - Inspect a transaction slip and manually force state update.

/checkin [booking_id] - Mark a guest as arrived and update room status to Occupied.

/checkout [booking_id] - Release room, update status to Dirty/Cleaning, and trigger invoice generation.

/rooms_status - Summary report of available, occupied, and out-of-order rooms.

3. Admin Role (Management Console)
Provides complete systems oversight, global data management, and operational analytics.

Key Features & Workflows
Global Configuration: Modify rates, create room types, and manage seasonal discount codes.

Staff Access Management: Issue or revoke access tokens for operational staff.

Mass Communication Engine: Send system-wide markdown broadcasts to all registered bot users regarding updates or promotions.

Core Command Reference
/admin - Access the main administration command panel interface.

/addroom / /editroom - Interactive setup guides for physical inventory modification.

/addstaff / /removestaff - Provision or de-provision staff profile flags for specific Telegram IDs.

/reports - Request instant generation of dynamic financial and reservation summaries.

/broadcast - Initiate a global markdown text broadcast to the entire client database.