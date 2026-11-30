# Bus Fleet Management and Booking System — Requirement Specification

## Overview
A seat-based bus booking and fleet management specification for an operator running 10–15 buses. It covers role-based capabilities for the **Admin / Bus Owner**, **Customer / User**, **Conductor / Staff**, and **System / Automated Rules**, including segment-based partial route allocation, multi-passenger relationship booking, and gender neighbor rules. *(Payment gateway flows and Notification are excluded from this scope).*

---

## 1. Admin / Bus Owner

### Fleet & Seat Layout Management
* Add, edit, and manage details for all 10–15 buses (bus number/name, category such as `AC` / `Non-AC` and `Seater` / `Sleeper`, and total seat count).
* Configure custom seat layouts per bus (such as `2x2`, `3x2`, or `Lower/Upper Deck`).
* Tag individual seats as `Ladies Only`, `Reserved / Staff` (for driver, conductor, or owner), or `Normal`.

### Route, Stops & Time Slots
* Add route stops in strict sequence (`Stop 1` $\rightarrow$ `Stop 2` $\rightarrow$ $\dots$ $\rightarrow$ `Stop N`) using a defined stop order.
* Configure `Boarding` and `Dropping` points at each stop along with expected arrival/departure times.
* Create daily trip time slots.
* Configure a mandatory `Buffer Time` (e.g., `60–120 minutes`) between trip completion and the next departure for cleaning, inspection, and crew rest.

### Rules, Controls & Overrides
* Toggle between segment-based seat allocation and `Full Trip Block` on specific trips when needed.
* Enable or disable a setting in configuration that controls whether male passengers booked together under the same booking (e.g., spouses or family) are allowed on seats marked permanently as `Ladies Only`.
* Override the `Gender Neighbor Rule` in special cases when explicitly needed.
* Configure the allowed luggage limit per seat.
* Configure the self-cancellation cutoff window (e.g., up to `12` or `24 hours` before departure).
* Block an entire bus on specific dates or times for maintenance, workshop repairs, or special trips.
* Block or restrict a customer account after a configured number of `No-Show` incidents (e.g., `2` no-shows).

### Booking Inspection & Phone / Walk-In Booking
* View all passengers, genders, and relationships under a `Booking ID` when opening a booking in the admin panel.
* Distinguish seats belonging to the same booking group (`Single Booking ID`) on the admin seat map with a group number or visual marker so adjacent opposite-gender passengers from the same group are immediately clear.
* View and `Approve` or `Reject` bookings in the `Pending Approval` queue (such as bookings with extra luggage or more than a set seat threshold, e.g., `> 5 seats`) with concise summary details (e.g., `"5 Seats - Family Group (2 Male, 3 Female) + Extra Luggage"`).
* Create bookings on behalf of phone or walk-in customers by entering boarding/dropping points, passenger gender, and relationships, updating live availability immediately.

---

## 2. Customer / User

### Login & Trip Search
* Sign in easily using `Mobile Number + OTP`.
* Search for buses and available seats using `From` stop, `To` stop, and `Travel Date`.

### Seat Selection & Passenger Details
* Select seats from a visual seat map reflecting the chosen route segment, showing available seats, booked/unavailable seats, and `Ladies Only` seats.
* Book one or more seats under a single booking (`Single Booking ID`) for oneself or on behalf of others (proxy booking), without requiring the logged-in account holder to be one of the passengers.
* Enter each passenger's `Name`, `Age`, and `Gender` (`Male`, `Female`, `Other`) after selecting seats.
* Specify relationships (`Self`, `Spouse`, `Parent/Child`, `Family/Relative`, `Friend/Co-traveler`) among passengers in the same booking.
* Declare extra luggage details when exceeding the per-seat allowance and submit the booking.

### Booking Management & Cancellation
* View booked trip details, boarding/dropping points, and approval status.
* Self-cancel a booking within the company's allowed cutoff window.

---

## 3. Conductor / Staff

### Passenger Manifest View
* View the full passenger manifest per seat for a selected trip.
* View stop-by-stop boarding and dropping details per seat when multiple passengers use the same seat across different segments, along with each passenger's `Group ID` and `Relationship` (e.g., `Seat 10: Arun [M] - Group #104 [Self], Seat 11: Anjali [F] - Group #104 [Spouse]`).
* View indicators for passengers carrying extra luggage.

### Boarding & No-Show Tracking
* Mark passengers as `Boarded` when they get on the bus.
* Mark absent passengers as `No-Show` and decide whether to open the seat for remaining downstream stops.

---

## 4. System / Automated Rules

* **Adjacent Seat Mapping:** Pre-map each seat's adjacent/neighbor seat so seating rules can be evaluated accurately.
* **Buffer Time Check:** Warn or block new trip slots that fall within the configured buffer time window.
* **Segment Overlap Blocking:** On a route $A \rightarrow B \rightarrow C \rightarrow D$, blocking a seat from $A$ to $B$ keeps it available for $B$ to $D$ while marking it unavailable for overlapping segments such as $A$ to $C$.
* **Temporary Seat Hold:** Temporarily lock selected seats on the chosen segment for a short window (e.g., `5–10 minutes`) during checkout, and automatically release them if time expires.
* **Gender Neighbor Enforcement & Exemptions:** Restrict adjacent seats from unrelated male passengers when a female passenger books a seat, while allowing adjacent opposite-gender seating within the same `Booking ID` when a relationship (`Spouse`, `Family`, `Friend`) is recorded. If a female passenger travels only from $A$ to $C$, release the adjacent seat restriction for male passengers on the $C$ to $D$ segment.
* **Auto-Confirm & Release on Cancel:** Auto-confirm standard bookings, and release occupied seats along with any associated gender locks when a booking is cancelled or marked as `No-Show`.