# Car Rental System (Java)

A simple console-based Car Rental System implemented in Java to demonstrate core object-oriented programming concepts and basic menu-driven application design.

This project is intended for learning and revision purposes, not for production use.

---

## Features

* Add and manage a fixed inventory of cars
* Register customers at runtime
* Rent available cars for a given number of days
* Return rented cars
* Prevent double-booking of the same car
* Calculate total rental price based on daily rate

All interaction happens through a command-line menu.

---

## Project Structure

The project is implemented in a single source file with multiple classes:

* `Main`

    * Entry point of the application
    * Creates initial cars and starts the menu

* `Car`

    * Represents a single car
    * Manages availability and price calculation

* `Customer`

    * Represents a customer
    * Stores customer ID and name

* `Rental`

    * Represents an active rental
    * Connects a `Car` with a `Customer` and rental duration

* `CarRentalSystem`

    * Core controller class
    * Manages lists of cars, customers, and rentals
    * Handles all menu operations

---

## How the System Works

At runtime, the system maintains three lists:

* `List<Car> cars` – all cars in the inventory
* `List<Customer> customers` – all registered customers
* `List<Rental> rentals` – all currently active rentals

### Renting a Car

1. User enters their name
2. System displays all available cars
3. User selects a car by ID and rental duration
4. System calculates total price
5. On confirmation:

    * Car is marked as unavailable
    * A new `Rental` record is created and stored

### Returning a Car

1. User enters the car ID
2. System verifies the car is currently rented
3. System finds the matching `Rental`
4. Car is marked as available again
5. Rental record is removed from active rentals

---

## Running the Project

### Requirements

* Java 8 or higher
* Any IDE or terminal with Java support

### Steps

1. Compile the program:

```bash
javac Main.java
```

2. Run the program:

```bash
java Main
```

3. Follow the on-screen menu instructions

---

## Sample Data

The system is initialized with three cars:

* `C001` – Toyota Camry – 60.0 per day
* `C002` – Honda Accord – 70.0 per day
* `C003` – Mahindra Thar – 100.0 per day

These are added in the `main()` method before starting the menu.

---

## Design Notes

* This project uses **composition**, not inheritance
* Availability state is stored inside the `Car` object
* Active rentals are tracked using a separate `Rental` class
* Object references (`==`) are used to match cars in rentals

---

## Limitations

This is a learning project with known limitations:

* No data persistence (all data is lost on exit)
* No input validation for negative days or empty names
* Customers are duplicated if the same person rents multiple times
* Customer ID generation is based on list size and is not robust
* No pricing rules such as tax, discounts, or late fees

---

## Learning Objectives

This project demonstrates:

* Basic class design in Java
* Encapsulation and object interaction
* Use of `ArrayList` for data management
* Menu-driven console application structure
* Separation between data models and control logic

---

## License

This project is for educational use only.
You are free to modify and extend it for learning purposes.
