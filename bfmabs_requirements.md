# Bus Fleet Management and Booking System — Requirement Specification

## Overview

A seat-based bus booking and fleet management specification for an operator running 10–15 buses across both **Short Distance** and **Intercity** routes. It covers role-based capabilities for the **Admin / Bus Owner**, **Customer / User**, **Conductor / Staff**, and **System / Automated Rules**, including segment-based partial route allocation, multi-passenger relationship booking, gender neighbor rules, dual-mode fare calculation, and a **Simulated Pre-Paid Payment** flow (designed so real payment gateways can be plugged in later without changing core booking logic).

## 1. Admin / Bus Owner

### Fleet & Seat Layout Management
* Add, edit, and manage details for all 10–15 buses (bus number/name, category such as `AC` / `Non-AC` and `Seater` / `Sleeper`, and total seat count).
* Configure custom seat layouts per bus (such as `2x2`, `3x2`, or `Lower/Upper Deck`).
* Tag individual seats as `Ladies Only`, `Reserved / Staff` (for driver, conductor, or owner), or `Normal`.

### Route, Stops & Time Slots
* Add route stops in strict sequence (`Stop 1` $\rightarrow$ `Stop 2` $\rightarrow$ $\dots$ $\rightarrow$ `Stop N`) using a defined stop order, along with inter-stop distances (`KM`).
* Configure `Boarding` and `Dropping` points at each stop along with expected arrival/departure times.
* Create daily trip time slots.
* Configure a mandatory `Buffer Time` (e.g., `60–120 minutes`) between trip completion and the next departure for cleaning, inspection, and crew rest.

### Dual Fare Management (Short Distance & Intercity)
* **Route Fare Mode Selection:** Choose the pricing model when creating or editing a route:
  * **Short Distance Mode (`Auto-Distance / Stage Slab`):** Configure a base fare (e.g., first `5 KM`) plus a per-kilometer rate, with automatic fare generation across all stops.
  * **Intercity Mode (`Stop-to-Stop Fare Matrix`):** Configure exact custom fares between major stop pairs in a matrix table, with optional auto-calculation from distance followed by manual admin overrides.
* **Smart Rounding Rule:** Configure automatic rounding rules (e.g., round up to the nearest `₹5` or `₹10`) to avoid fractional currency issues.
* **Bus & Seat Tier Pricing (Intercity / Optional):** Configure fare adjustments (fixed amount or percentage) based on bus category (`AC` vs `Non-AC`, `Sleeper` vs `Seater`) and seat position (e.g., `Lower Berth` vs `Upper Berth`, or front-row/window seats).
* **Age-Based Concessions:** Define rules for child tickets (e.g., free under age `5` without a separate seat, `50%` half-ticket for ages `5–12`) and optional senior citizen discounts.
* **Seasonal / Weekend Pricing:** Configure date-based or weekend fare multipliers/surcharges (e.g., `+10%` or `+20%` during holidays and weekends).
* **Extra Luggage Charges:** Set a custom extra luggage fee during booking approval when a passenger exceeds the free luggage allowance before releasing the booking for customer payment.

### Rules, Controls & Overrides
* Toggle between segment-based seat allocation and `Full Trip Block` on specific trips when needed.
* Enable or disable a setting in configuration that controls whether male passengers booked together under the same booking (e.g., spouses or family) are allowed on seats marked permanently as `Ladies Only`.
* Override the `Gender Neighbor Rule` in special cases when explicitly needed.
* Configure the allowed luggage limit per seat.
* Configure the self-cancellation cutoff window (e.g., up to `12` or `24 hours` before departure) and optional cancellation fee/refund rules.
* Block an entire bus on specific dates or times for maintenance, workshop repairs, or special trips.
* Block or restrict a customer account after a configured number of `No-Show` incidents (e.g., `2` no-shows).

### Booking Inspection, Payment Tracking & Phone / Walk-In Booking
* View all passengers, genders, relationships, calculated fares, and payment status (`Paid (Simulated)`, `Payment Pending`, `Refund Initiated`, `Refunded`) under a `Booking ID` when opening a booking in the admin panel.
* Distinguish seats belonging to the same booking group (`Single Booking ID`) on the admin seat map with a group number or visual marker so adjacent opposite-gender passengers from the same group are immediately clear.
* View and `Approve` or `Reject` bookings in the `Pending Approval` queue (such as bookings with extra luggage or more than a set seat threshold, e.g., `> 5 seats`) with concise summary details (e.g., `"5 Seats - Family Group (2 Male, 3 Female) + Extra Luggage"`). When approving extra luggage, enter the luggage charge so the customer can proceed to payment.
* Create bookings on behalf of phone or walk-in customers by entering boarding/dropping points, passenger gender, age, and relationships, and marking payment status as `Paid (Manual/Cash)` or `Pending Payment`.
* View the **Trip Revenue & Booking Summary** showing confirmed paid bookings, pending payments, and simulated refunds per trip.

## 2. Customer / User

### Login & Trip Search
* Sign in easily using `Mobile Number + OTP`.
* Search for buses, available seats, and segment fares using `From` stop, `To` stop, and `Travel Date`.

### Seat Selection, Passenger Details & Simulated Payment
* Select seats from a visual seat map reflecting the chosen route segment, showing available seats, booked/unavailable seats, `Ladies Only` seats, and seat-tier pricing differences.
* Book one or more seats under a single booking (`Single Booking ID`) for oneself or on behalf of others (proxy booking), without requiring the logged-in account holder to be one of the passengers.
* Enter each passenger's `Name`, `Age`, and `Gender` (`Male`, `Female`, `Other`) after selecting seats (used for both gender rules and age-based fare concessions).
* Specify relationships (`Self`, `Spouse`, `Parent/Child`, `Family/Relative`, `Friend/Co-traveler`) among passengers in the same booking.
* Declare extra luggage details when exceeding the per-seat allowance and review the itemized fare breakdown before proceeding.
* **Simulated Pre-Paid Checkout:** Complete payment via a simulated payment screen (`Confirm & Simulate Payment` / `Simulate Payment Failure`) within the `10-minute` seat lock window to confirm the ticket. Bookings requiring admin approval (e.g., extra luggage) move to `Pending Approval` first and present a `Pay Now` option once approved.

### Booking Management, Cancellation & Refund Tracking
* View booked tickets, boarding/dropping points, approval status, payment receipt status (`Paid`), and refund status (`Refund Initiated (Simulated)` / `Refunded`).
* Self-cancel a confirmed booking within the company's allowed cutoff window, triggering seat release and simulated refund tracking.

## 3. Conductor / Staff

### Passenger Manifest & Payment Status View
* View the full passenger manifest per seat for a selected trip, including each passenger's payment verification badge (`PAID` vs `UNPAID / Collect ₹...` for unpaid manual phone bookings).
* View stop-by-stop boarding and dropping details per seat when multiple passengers use the same seat across different segments, along with each passenger's `Group ID` and `Relationship` (e.g., `Seat 10: Arun [M] - Group #104 [Self] - PAID`, `Seat 11: Anjali [F] - Group #104 [Spouse] - PAID`).
* View indicators for passengers carrying extra luggage.

### Boarding & No-Show Tracking
* Mark passengers as `Boarded` when they get on the bus (and mark any unpaid manual booking as collected if applicable).
* Mark absent passengers as `No-Show` and decide whether to open the seat for remaining downstream stops.

## 4. System / Automated Rules
* **Adjacent Seat Mapping:** Pre-map each seat's adjacent/neighbor seat so seating rules can be evaluated accurately.
* **Buffer Time Check:** Warn or block new trip slots that fall within the configured buffer time window.
* **Dynamic Fare Calculation & Rounding:** Automatically compute segment fares based on the route's configured mode (`Short Distance` per-KM/slab or `Intercity` matrix), apply seat/bus tier adjustments, age concessions, and seasonal rules, and round the final figure according to the admin's rounding rule.
* **Segment Overlap Blocking:** On a route $A \rightarrow B \rightarrow C \rightarrow D$, blocking a seat from $A$ to $B$ keeps it available for $B$ to $D$ while marking it unavailable for overlapping segments such as $A$ to $C$.
* **10-Minute Payment Lock & Auto-Release:** Place selected seats in `Payment Pending (Locked)` status on the chosen segment for `10 minutes` during checkout. Confirm the booking immediately upon `Payment Success`, or automatically unlock and release the seats if payment fails or the `10-minute` timer expires.
* **Gender Neighbor Enforcement & Exemptions:** Restrict adjacent seats from unrelated male passengers when a female passenger books a seat, while allowing adjacent opposite-gender seating within the same `Booking ID` when a relationship (`Spouse`, `Family`, `Friend`) is recorded. If a female passenger travels only from $A$ to $C$, release the adjacent seat restriction for male passengers on the $C$ to $D$ segment.
* **Cancellation & Refund State Management:** Upon valid self-cancellation, immediately release the occupied seats and any associated gender locks, and update the booking's payment record to `Refund Initiated (Simulated)`.