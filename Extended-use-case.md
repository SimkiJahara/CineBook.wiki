# Use Case Specifications

## 1. Register Account
**Actor:** Buyer (Movie Patron), Theater Owner  
**Scenario:**

1. User selects “Register” from landing page.
2. System prompts role selection:
   * Buyer → Personal account
   * Theater Owner → Business account
3. User fills role-specific form:
   * **Buyer:** Full Name, Email, Phone, Password, Confirm Password
   * **Theater Owner:** Business Name, Owner Name, Email, Phone, Password, License #
4. User submits → System validates:
   * Format, uniqueness (email/phone), password strength
5. System sends OTP to Email or Phone.
6. User enters OTP → System verifies.
7. Account created with assigned role and auto-login.
8. Redirect to role-based dashboard.

**Preconditions:**
* Valid email & phone accessible
* Internet connection

**Postconditions:**
* User account created

---

## 2. Log In
**Actor:** Buyer, Theater Owner  
**Scenario:**

1. User enters Email/Phone + Password.
2. Clicks “Log In”.
3. System validates credentials.
4. **Success:**
   * Redirect to role-specific dashboard
5. **Failure:**
   * Show “Incorrect credentials”
   * Increment failed attempts
   * After 5 fails → 15-min lockout

**Preconditions:** Registered account exists  
**Postconditions:**
* Dashboard loaded

---

## 3. Log In (Two-Step Verification)
**Actor:** Super Admin (Platform Owner)  
**Scenario:**

1. Admin enters Email/Phone + Password.
2. System validates → sends 6-digit code
3. Admin enters code
4. **Success:** Access to Admin Panel
5. **Failure (3 attempts):** Account locked → manual unlock required

**Preconditions:**
* 2FA enabled during registration
* Device with authenticator/SMS available

**Postconditions:**
* Secure admin session
* High-privilege access granted

---

## 4. View/Edit Profile
**Actor:** Buyer, Theater Owner  
**Scenario:**

1. Logged-in user clicks “Profile”.
2. System shows pre-filled form with current data.
3. User edits:
   * **Buyer:** Name, Phone, Email, Password, Avatar
   * **Theater Owner:** Business Name, Address, Contact, Bank Details, Logo
4. Clicks “Save” → System validates.
5. Password change: Requires current password
6. Email/Phone change: Triggers OTP re-verification
7. Success → “Profile updated”

**Preconditions:** User is logged in  
**Postconditions:**
* Profile updated in DB
* Session refreshed if claims changed
* Re-verification pending if contact updated

---

## 5. View Movie Listings
**Actor:** Guest, Buyer  
**Scenario:**

1. User opens Homepage or Movies tab.
2. System displays 3 dynamic lists:
   * Now Showing (today)
   * This Week
   * Coming Soon
3. Each movie card includes:
   * Poster, Title, Genre, Language, Duration, Rating, Cast
   * Available Theaters (branch list with show count)
4. User clicks theater branch → redirects to Screening Listings with auto-filters (movie + branch)

**Postconditions:**
* Movies browsable without login
* Seamless navigation to showtimes

---

## 6. Filter Movie Listings
**Actor:** Guest, Buyer  
**Scenario:**

1. On Movie Listings page.
2. User applies filters:
   * Title (autocomplete)
   * Genre (multi-select)
   * Duration (slider)
   * Language
   * Format (2D/3D)
   * Age Rating
3. System live-updates movie cards.
4. Clicking a branch preserves filters in next view.

**Preconditions:** On movie listings page  
**Postconditions:**
* Filtered movie list
* Filter state persisted in URL

---

## 7. View Screening Listings
**Actor:** Guest, Buyer  
**Scenario:**

1. User enters Screening Listings (via movie card or search).
2. System shows screening cards with:
   * Movie Poster/Title
   * Theater Company, Branch, Hall #
   * Date, Start Time, Format
   * Price range
3. User clicks screening → goes to Seat Selection

**Postconditions:**
* Showtime selection enabled

---

## 8. Filter Screening Listings
**Actor:** Guest, Buyer  
**Scenario:**

1. On Screening Listings.
2. Filters:
   * Movie, Company, Branch
   * Date, Time Range
   * Price Range
3. Real-time update of screening cards.
4. Click screening → proceed to seat map.

**Preconditions:** On screening page  
**Postconditions:**
* Refined showtime list

---

## 9. Select Seats (Real-Time)
**Actor:** Buyer  
**Scenario:**

1. Buyer selects showtime.
2. System loads interactive seat map
3. Seat states (live):
   * Available → Green
   * Soft-held (by others) → Gray (blinking)
   * Booked → Red
   * Blocked → Striped
4. Buyer selects up to 8 seats.
5. System applies 10-minute soft hold → seats turn Yellow.
6. Shows price breakdown + seat summary.
7. Click “Proceed” → go to payment.
8. Timer expires → release seats + notify.

**Preconditions:**
* Logged in
* Showtime selected

**Postconditions:**
* Seats temporarily reserved

---

## 10. Apply Promo Code
**Actor:** Buyer  
**Scenario:**

1. On Payment page.
2. Enter promo code in field.
3. System checks:
   * Validity, expiry
   * Applicability (movie, theater, user, seat type)
   * Usage limit (per user/total)
   * Not previously used
4. **Valid:** Apply discount → update total
5. **Invalid:** Show error
6. Promo logged in booking

**Preconditions:**
* Seats selected
* Valid code exists

**Postconditions:**
* Discount applied
* Booking reflects new total

---

## 11. Make Payment
**Actor:** Buyer  
**Scenario:**

1. Payment page shows:
   * Seats, total (with promo), breakdown
2. Choose method: **bKash | Nagad | Card | Mobile Banking**
3. User completes payment.
4. System validates: amount, status
5. **Success:**
   * Mark seats BOOKED
   * Generate Ticket ID + QR
   * Update Booking History
   * Trigger Email + SMS
   * Redirect to Ticket Confirmation
6. **Failure:** Release seats, allow retry

**Preconditions:**
* Seats soft-held
* Logged in

**Postconditions:**
* Payment recorded
* Ticket issued
* Seats permanently booked

---

## 12. Receive Ticket & QR Code
**Actor:** Buyer  
**Scenario:**

1. Post-payment → system triggers delivery.
2. **Email:**
   * Full summary
   * QR Code
   * Booking ID
3. **SMS:**
   * Summary
   * Booking ID
4. At venue: Staff scans QR → system validates
5. First valid scan → mark USED

**Preconditions:**
* Payment successful
* Valid contact info

**Postconditions:**
* Ticket delivered
* Entry-ready QR
* Delivery logged

---

## 13. View Booking History
**Actor:** Buyer  
**Scenario:**

1. Click “My Bookings”.
2. System shows past & upcoming with:
   * Movie, Date, Time, Theater
   * Seats, Status, QR (download)
3. Filter by status/date

**Preconditions:** Logged in, has bookings  
**Postconditions:**
* Booking list displayed

---

## 14. Cancel Booking
**Actor:** Buyer  
**Scenario:**

1. Select upcoming booking.
2. Click “Cancel” (only if >2 hrs before show)
3. Confirm →
   * Status → CANCELLED
   * Seats released
   * Refund initiated (if within policy)
   * Email/SMS confirmation
4. Refund via original method

**Preconditions:**
* Booking cancellable
* Within time window

**Postconditions:**
* Booking cancelled
* Refund processed
* Seats freed

---

## 15. Schedule a Screening
**Actor:** Theater Owner  
**Scenario:**

1. Select date → hall
2. System shows existing screenings in hall (with time blocks)
3. Select movie from platform DB
4. Set start time → system checks clash (start overlaps end, or end overlaps next)
5. Set price per seat type (hall-specific)
6. Click “Save Draft” → stored as unpublished

**Preconditions:** Logged in as branch manager  
**Postconditions:**
* Draft screening saved

---

## 16. Manage Unpublished Screenings
**Actor:** Theater Owner  
**Scenario:**

1. View draft screenings (by date → hall)
2. Each card: movie, time, prices, countdown
3. **Actions:**
   * Edit → reopen form
   * Delete → confirm → remove
   * Publish → review → make live
4. Reminders: Email 7 & 3 days before if unpublished
5. Auto-delete: If not published by showtime

**Preconditions:** Drafts exist  
**Postconditions:**
* Screening published or removed

---

## 17. View Published Screenings
**Actor:** Theater Owner  
**Scenario:**

1. View live upcoming screenings
2. Card shows:
   * Movie, time, prices
   * Tickets sold per seat type
3. Click → real-time seat map (booked seats shown)

**Preconditions:** Published screenings exist  
**Postconditions:**
* Sales monitoring enabled

---

## 18. View Past Screenings
**Actor:** Theater Owner  
**Scenario:**

1. Pick past date
2. System shows all screenings (by hall)
3. Per screening:
   * Movie, time
   * Seats sold
   * Total revenue

**Preconditions:** Past data exists  
**Postconditions:**
* Revenue report generated

---

## 19. Manage Theater Profile
**Actor:** Theater Owner  
**Scenario:**

1. Edit: Name, Address, Contact, Bank, Logo, Description
2. Upload verification docs (first-time or update)
3. Save → updates public view

**Preconditions:** Logged in, theater verified  
**Postconditions:**
* Profile updated platform-wide

---

## 20. Manage Seat Layout of Halls
**Actor:** Theater Owner  
**Scenario:**

1. Select hall
2. Open seat grid editor
3. Define:
   * Rows, seats
   * Types (Standard, Premium, VIP, Accessible)
   * Prices per type
   * Blocked seats
4. Save → applies to all future screenings

**Preconditions:** Hall selected  
**Postconditions:**
* Seat layout saved

---

## 21. Request Movie Addition
**Actor:** Theater Owner  
**Scenario:**

1. Enter EIDR (global movie ID)
2. System checks DB
3. **Exists:** “Already available as [Title]”
4. **Not found:** Forward to Super Admin
5. Admin adds via TMDB/EIDR sync
6. Owner notified when live

**Preconditions:** Logged in  
**Postconditions:**
* Request submitted or rejected

---

## 22. Create Platform-Wide Discounts
**Actor:** Super Admin  
**Scenario:**

1. Go to Promotions → Global Promo
2. Set:
   * Code, Discount (%/fixed)
   * Scope: All / Specific theaters / Genres
   * Validity dates
   * Usage limits
3. Publish → active across platform

**Preconditions:** Admin access  
**Postconditions:**
* Global promo live