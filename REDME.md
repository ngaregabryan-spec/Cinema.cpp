# 🎬 Cinema Seat Booking System

A simple console-based cinema seat booking system written in C++.

## Description
This program simulates a cinema seat booking system with a 5-row by 7-column seat layout. Users can view, book, cancel, and check available seats through a simple menu.

## Features
- View the full seat layout
- Book a single seat
- Book a block of seats in a row
- Cancel an existing booking
- Display all available seats

## How to Run
Make sure you have g++ installed, then in your terminal:
```
run Cinema.cpp
```

## How to Use
When the program runs, you will see a menu:
```
====== Cinema Seat Booking Menu ======
1. View Seat Layout
2. Book a Single Seat
3. Book a Block of Seats
4. Cancel a Seat Booking
5. Display Available Seats Only
6. Exit
```
Type a number (1-6) and press Enter to select an option.

## Seat Layout
- The cinema has **5 rows** and **7 columns**
- Seats are **0-based** (rows 0-4, columns 0-6)
- `0` means the seat is **Available**
- `1` means the seat is **Booked**

## Example Usage
- To book seat in row 2, column 3 → enter: `2 3`
- To book a block of 3 seats starting at row 1, column 0 → enter: `1 0 3`
- To cancel seat at row 2, column 3 → enter: `2 3`

## Author
Brian Ngarega