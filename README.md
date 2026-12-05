# 🚌 Bus Reservation System

## About the Project

A console-based **Bus Reservation System** developed using Python. This project allows users to manage bus reservations through an interactive menu-driven interface.

Users can view available buses, check seat availability, book tickets, cancel reservations, and search booking details. The system also supports age-based fare discounts and file handling to maintain booking records.

## Features

- **View Buses:** Display available buses, routes, departure timings, and ticket fares.
- **Seat Availability:** Check booked and available seats.
- **Book Tickets:** Reserve seats by entering passenger details.
- **Fare Calculation:** Calculate ticket fares based on passenger age.
  - Children below 12 years receive a 50% discount.
  - Senior citizens aged 60 years and above receive a 30% discount.
- **Cancel Tickets:** Cancel existing reservations and release seats.
- **View Booking:** Display complete booking details using a booking ID.
- **Search Booking:** Search reservations using passenger names or booking IDs.
- **Data Persistence:** Save and retrieve booking information using a text file.

## Available Bus Routes

| Bus ID | Route | Departure | Fare |
|---|---|---|---|
| B101 | Pune – Mumbai | 08:00 AM | Rs. 450 |
| B102 | Pune – Nashik | 09:30 AM | Rs. 350 |

## Project Structure

```text
Bus-Booking-System/
│
├── Bus_Booking_System.py
├── README.md
└── bookings.txt
```

**Note:** `bookings.txt` is created automatically when booking data is saved, if it does not already exist.

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Adiz24/Bus-Booking-System.git
```

### 2. Navigate to the Project Folder

```bash
cd Bus-Booking-System
```

### 3. Run the Program

```bash
python Bus_Booking_System.py
```

**Requirements:** Python 3.x. No external libraries are required.

## How It's Built

The project uses Object-Oriented Programming and Python data structures to manage bus reservations.

- **Passenger Class:** Stores passenger name and age.
- **Booking Class:** Stores booking ID, passenger object, bus ID, seat number, fare, and booking status.
- **Dictionary:** Stores bus information, including routes, departure times, total seats, and fares.
- **List:** Maintains booking records.
- **Set:** Created separately for each bus in the bus-display function to track its confirmed booked seats and calculate available seats.
- **File Handling:** The `save_data()` function stores booking records in `bookings.txt` using pipe-separated values (`|`). The `load_data()` function reads the file when the application starts and restores the booking records.

Cancelled bookings remain in the records with their status updated to `CANCELLED`.

## Sample Output

The following output was captured by running the program with a fresh booking file.

```text
===== BUS RESERVATION SYSTEM =====
1. View Buses
2. View Available Seats
3. Book Ticket
4. Cancel Ticket
5. View Booking
6. Search Passenger / Booking
7. Exit
Enter your choice: 3
Enter passenger name: Rahul
Enter age: 25
Enter Bus ID: B101
Enter seat number: 1

Booking successful!
Booking ID: ST1001
Passenger: Rahul
Bus: B101
Seat: 1
Fare: Rs. 450

===== BUS RESERVATION SYSTEM =====
1. View Buses
2. View Available Seats
3. Book Ticket
4. Cancel Ticket
5. View Booking
6. Search Passenger / Booking
7. Exit
Enter your choice: 4
Enter Booking ID: ST1001
Are you sure you want to cancel? (yes/no): yes
Ticket cancelled. Seat is now available.

===== BUS RESERVATION SYSTEM =====
1. View Buses
2. View Available Seats
3. Book Ticket
4. Cancel Ticket
5. View Booking
6. Search Passenger / Booking
7. Exit
Enter your choice: 7
Thank you for using the Bus Reservation System.
```

## What I Learned

- Implementing classes and objects to organize passenger and booking information.
- Using dictionaries, lists, and sets to manage reservation data.
- Checking seat availability and preventing duplicate confirmed bookings.
- Updating booking status during ticket cancellation.
- Saving and restoring booking records using file handling.
- Applying conditional logic and exception handling for user inputs.

## Future Improvements

- Integrate MySQL to manage booking records.
- Add more bus routes and departure schedules.
- Develop a graphical user interface (GUI).
