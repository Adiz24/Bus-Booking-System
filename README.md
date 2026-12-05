# Bus Reservation System

A console-based bus booking program in Python. I built it to practice
object-oriented programming and file handling by making something that
behaves like a real booking system.

## What it does

- Shows available buses with route, departure time, and fare
- Checks which seats are booked and which are free
- Books tickets using passenger details
- Applies age-based fares: 50% off for children under 12, 30% off for
  seniors (60+)
- Cancels a booking and frees the seat
- Looks up a booking by booking ID, or searches by passenger name
- Saves bookings to `bookings.txt` so they're still there next time you run it

## Current routes

| Bus ID | Route          | Departure | Fare |
|--------|----------------|-----------|------|
| B101   | Pune – Mumbai  | 08:00 AM  | ₹450 |
| B102   | Pune – Nashik  | 09:30 AM  | ₹350 |

## How to run

You need Python 3. There are no external libraries.

```bash
git clone https://github.com/Adiz24/[exact-repo-name].git
cd [exact-repo-name]
python Bus_Booking_System.py
```

`bookings.txt` is created automatically on the first booking.

## Example run

```text
[paste a real terminal output here: show the menu and one booking]
```

## How it's built

- A [class name] class holds [what it stores], and [other class] handles
  [what it does].
- I used [a dictionary / set / list] to track seats because [your reason].
- Bookings are saved in `bookings.txt` as [describe the format briefly].

## Problems I ran into

- [One real bug or design problem, and how you fixed it.
  For example: what went wrong when you cancelled a ticket, or when
  the program was restarted.]

## What I'd improve

- Move bookings from a text file to a database such as MySQL
- Add more routes
- Add a simple GUI
