# Hotel Reservation System

A console-based Java application to search, book and manage hotel rooms.
Built for the CodeAlpha Java Programming Internship (Task 4).

## Features
- Three room categories: Standard, Deluxe and Suite
- Search available rooms by date and category
- No double booking for overlapping dates
- Simulated payment by card, UPI or net banking
- Cancel a booking and get a refund based on the policy
- View bookings by reservation ID or guest name
- Bookings are saved to CSV files

## How to run
Requires Java 8 or newer.

```
javac -d out src/*.java
java -cp out Main
```

Run these commands from the project folder.

## Test payment details
- Card: `4111 1111 1111 1111`
- UPI: `name@okbank`

No real payment is made.

## Technologies
Java, OOP, collections, Java Time API, file handling
