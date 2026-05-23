 #  1. * * Access control is enforced at the command level via custom middleware verifying the user's Telegram ID against the database
 * Feature / Command                           | Guest/User (/start) | Resort Staff | Super Admin**


 * Browse Rooms & Check Availability           |         ✅         |      ✅      |    ✅

 * Book a Room & Submit Slips                  |         ✅         |      ❌      |    ✅

 * View Own Booking History                    |         ✅         |      ❌      |    ❌

 * Verify Payments & Approve Bookings          |         ❌         |      ✅      |    ✅

 * Update Room & Housekeeping Status           |         ❌         |      ✅      |    ✅

 * Add/Edit/Delete Rooms                       |         ❌         |      ❌      |    ✅

 * Manage Staff Accounts & Permissions         |         ❌         |      ❌      |    ✅

 * Broadcast Messages & View Financial Reports |         ❌         |      ❌      |    ✅
  
