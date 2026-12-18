# CineSnap – Movie Ticket Booking System

A Core Java console application developed as a Java training project. It simulates movie ticket booking using object-oriented programming and a menu-driven interface.

## Features
- In-memory user registration and login, with a three-attempt login limit
- Telugu, Hindi and English movie catalogs
- Regular (Rs. 200), Medium (Rs. 300) and VIP (Rs. 500) ticket categories
- Ticket quantity selection and total calculation with a fixed 18% demonstration tax
- Booking summary and ANSI-colored console output

## Technologies and concepts
Core Java, encapsulation, classes and objects, constructors, arrays, static members, Scanner, loops and switch statements.

## Run locally
Install a Java JDK and open a terminal in the repository folder. No external dependencies are required.

```sh
javac Proj.java
java MovieBookingApp
```

## Example workflow
1. Register with a sample username and numeric password.
2. Log in with the same credentials.
3. Select a movie language and movie.
4. Choose a ticket category and quantity.
5. View the booking summary. Two Regular tickets cost Rs. 472 including the demonstration tax.

## Source structure
`Proj.java` contains ConsoleColors, User, Movie, Ticket and MovieBookingApp classes. MovieBookingApp is the entry point.

## Verification and limitations
The original source compiles and the registration, login and Telugu Regular-ticket booking happy path was smoke-tested. Other paths have not been comprehensively tested. This is an educational simulation: credentials are numeric and stored in memory without hashing, there is no database, seat inventory or real payment integration, and invalid numeric input, movie choices and non-positive quantities need stronger validation. The English movie lookup also uses the Hindi catalog count. ANSI colors depend on terminal support. Use dummy credentials only.
