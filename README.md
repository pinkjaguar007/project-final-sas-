# Railway Manager

Console application to manage train trips and tickets, written in JavaScript (Node.js) as a final project. It runs in the terminal and stores everything in memory (two arrays for trips and tickets, plus a list of cancelled seats).

## Features

- Show all trips with departure, destination, times, price and available seats
- Buy a ticket by name and trip ID (seats freed by a cancellation are reused first)
- Show all tickets
- Cancel a ticket and free its seat
- Search tickets by passenger name
- Filter trips by departure city
- Sort trips by price (bubble sort)
- Statistics: number of tickets sold, total revenue and best-selling trip

## Run

```bash
npm install
npm start
```

Or directly:

```bash
node project-final-sas.js
```

## Notes

- The 20 trips and 20 tickets are sample data defined at the top of `project-final-sas.js`.
- Each trip has 50 seats, the price is in DH.
- The menu loops until you choose `0` to quit.
