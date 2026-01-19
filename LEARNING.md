# Car Rental System – Learning Notes

These notes are written for future-you, when you vaguely remember writing this project and wonder what on earth you were thinking.
This document explains the **design**, **classes**, and **menu flow** of the Car Rental System based strictly on the code in `Main.java`.

---

## PART 1 – System Design & Class Responsibilities

### 1. Overall Architecture

This is a simple **console-based, object-oriented car rental system**.

Core idea:

* `Car` represents a rentable vehicle
* `Customer` represents a user
* `Rental` represents an active rental (Car + Customer + Days)
* `CarRentalSystem` manages everything
* `Main` bootstraps the system and starts the menu

Relationships:

* One `Rental` has **one Car** and **one Customer**
* One `CarRentalSystem` has:

    * `List<Car> cars`
    * `List<Customer> customers`
    * `List<Rental> rentals`

No inheritance is used. This is **composition**, not is-a relationships.

---

### 2. Class: `Car`

Purpose: Represent a single car and manage its availability and pricing.

Fields:

* `carId` – unique identifier (String)
* `brand` – company name
* `model` – model name
* `basePricePerDay` – cost per day
* `isAvailable` – whether the car can be rented

Key Methods:

```java
public double calculatePrice(int rentalDays)
```

* Returns `basePricePerDay * rentalDays`
* No discounts, no validation, simple multiplication

```java
public void rent()
```

* Sets `isAvailable = false`

```java
public void returnCar()
```

* Sets `isAvailable = true`

Design Notes:

* Availability is stored inside `Car` itself
* No external class controls this directly
* This avoids inconsistent state

---

### 3. Class: `Customer`

Purpose: Store customer identity.

Fields:

* `customerID`
* `name`

Key Notes:

* No setters
* Customers are immutable after creation
* IDs are auto-generated in menu as:

```java
"CUS" + (customers.size() + 1)
```

This means:

* IDs are sequential
* If you delete customers later, IDs can repeat (potential bug)

---

### 4. Class: `Rental`

Purpose: Represent an **active rental record**.

Fields:

* `Car car`
* `Customer customer`
* `int days`

This class is just a data holder.
No business logic here.

Why this class exists:

* You need to know **which customer rented which car for how many days**
* Instead of storing scattered info, you group it in one object

---

### 5. Class: `CarRentalSystem`

This is the **core controller class**.

Fields:

* `List<Car> cars` – all cars in system
* `List<Customer> customers` – all customers who ever rented
* `List<Rental> rentals` – currently active rentals

Important Methods:

#### `addCar(Car car)`

* Adds a car to inventory

#### `addCustomer(Customer customer)`

* Stores new customer

#### `rentCar(Car car, Customer customer, int days)`

Logic:

1. Check `car.isAvailable()`
2. If yes:

    * `car.rent()`
    * `rentals.add(new Rental(...))`
3. Else:

    * Print "Car is not available"

This ensures:

* A rented car cannot be rented again

#### `returnCar(Car car)`

Logic:

1. Set `car.returnCar()`
2. Search `rentals` list for matching car using:

```java
if (rental.getCar() == car)
```

3. Remove that rental from list

Important detail:

* Comparison uses `==`, not `.equals()`
* This works because you are comparing **object references**, not IDs

---

## PART 2 – Menu Flow & Runtime Behavior

### 1. Program Startup (Main class)

In `main()`:

```java
CarRentalSystem rentalSystem = new CarRentalSystem();
```

Cars are preloaded:

* C001 – Toyota Camry – 60/day
* C002 – Honda Accord – 70/day
* C003 – Mahindra Thar – 100/day

Then:

```java
rentalSystem.menu();
```

This starts the infinite menu loop.

---

### 2. Menu Loop Structure

Menu runs inside:

```java
while(true)
```

Options:

1. Rent a Car
2. Return a Car
3. Exit

Input handling:

* `scanner.nextInt()` for choice
* `scanner.nextLine()` used to clear buffer

---

### 3. Option 1 – Rent a Car

Flow:

1. Ask for customer name

2. Display available cars:

```java
for (Car car : cars) {
    if (car.isAvailable()) {
        print car details
    }
}
```

Only cars with `isAvailable == true` are shown.

3. Ask for:

* Car ID
* Number of rental days

4. Create new customer:

```java
Customer newCustomer = new Customer("CUS" + (customers.size() + 1), name);
addCustomer(newCustomer);
```

5. Search for selected car:

```java
if (car.getCarId().equals(carID) && car.isAvailable())
```

6. If car found:

* Calculate price
* Show rental summary
* Ask confirmation (Y/N)

7. If confirmed:

```java
rentCar(selectedCar, newCustomer, rentalDays);
```

8. If not confirmed:

* Rental is canceled
* No state changes happen

Failure cases:

* Invalid ID
* Car not available

---

### 4. Option 2 – Return a Car

Flow:

1. Ask for car ID

2. Find rented car:

```java
if (car.getCarId().equals(carID) && !car.isAvailable())
```

3. Find matching rental:

```java
if (rental.getCar() == carToReturn)
```

4. If found:

```java
returnCar(carToReturn);
```

5. Print success message with customer name

Failure cases:

* Car ID does not exist
* Car is not currently rented
* Rental record missing

---

### 5. Option 3 – Exit

Breaks the loop and prints:

```text
Thank you for using the Car Rental System!
```

---

## Design Limitations (Important for Future You)

These are not bugs, but **design weaknesses**:

1. No persistence

* All data is lost when program exits

2. No validation on:

* Negative rental days
* Empty customer name

3. Customer duplication

* Same person renting twice becomes two different customers

4. ID generation flaw

* Based on `customers.size()`
* Deleting customers later can break uniqueness

5. Price logic is trivial

* No taxes
* No discounts
* No late fees

---

## Key OOP Concepts Used

* Encapsulation

    * All fields are private
    * Access through getters

* Composition

    * `Rental` has a `Car` and a `Customer`

* Separation of concerns

    * `Car` handles availability
    * `Rental` holds relationship
    * `CarRentalSystem` controls flow

---

## Final Summary

This project demonstrates:

* Basic class design
* Object interaction
* List management
* Menu-driven console programs

If you forget how this works in the future, remember:

> `CarRentalSystem` is the brain.
> `Car` controls availability.
> `Rental` connects car and customer.
> Menu is just a UI layer over these operations.

That is the entire system in one sentence.
