# Smart Parking Management System

A web-based Object-Oriented Parking Management System written in Java. It automates vehicle entry, slot assignment, time tracking, fee calculation, payment, reservations, and exit, with separate sign-ins for administrators, parking attendants, and drivers.

---

## Student Information

| | |
|---|---|
| **Full name** | MICAH A. JIMENEZ |
| **Course** | Object-Oriented Software Development |
| **Year and section** | MIT 1 |
| **GitHub** | [micahjimenez921](https://github.com/micahjimenez921) |

---

## Project Overview

**The problem:** small parking lots often track vehicles, time, and payments on paper. This leads to double-booked slots, wrong fees, lost tickets, and no record of income.

**The purpose:** SmartPark is the individual capstone project for Object-Oriented Software Development. It replaces the paper process with one web application. It simulates the full lifecycle of a driver entering a parking facility, being assigned a slot, having their parking time tracked, paying the fee, and exiting.

The system is built around Object-Oriented design principles (encapsulation, inheritance, polymorphism, and abstraction) and is modeled with UML diagrams (Use Case, Class, Sequence, and Activity).

### Who uses the system

Every person signs in with their own account. What they see depends on their role, and the server checks the role on every request, not only in the menu.

| Role | What they can do |
|---|---|
| Administrator | Everything an attendant can do, plus change prices and slots on the Settings page and manage accounts on the Users page |
| Parking Attendant | Operate the dashboard: register vehicles, handle exit and payment, view tickets, receipts and reports, and manage reservations |
| Driver | See their own parked vehicles and the fee so far, pay by card, GCash, or PayMaya, look back at past payments and receipts, reserve a slot, and save their plate numbers |

Drivers can register themselves on the sign-in page. Staff accounts can only be created by an administrator.

---

## Objectives

1. Apply OOP principles in a real-world scenario, for example private slot state, the Vehicle, ParkingSlot and User class hierarchies, and the PaymentMethod and FeeStrategy interfaces.
2. Design a complete UML model (Use Case, Class, Sequence, Activity) that reflects the implemented system.
3. Automate parking operations: slot assignment, duration tracking, fee computation, and payment.
4. Protect data and access: no double-booking of slots, no duplicate plate numbers, payment before a slot is released, hashed passwords, and role-based access.
5. Keep the architecture modular so real hardware (barrier gates, sensors), real payment gateways, and a database can be added later.
6. Keep a maintainable codebase with clear separation between entities, services, storage, security, and the web API.

---

## Features

### Parking operations
- **Vehicle entry**: registers the vehicle type (car, motorcycle, or truck), plate number, and owner.
- **Automatic slot assignment**: finds the first free slot of the chosen type (Regular, Handicapped, or VIP).
- **Ticket generation**: records the entry time and issues a unique ticket. Tickets and receipts can be printed.
- **Fee calculation**: hourly rates per slot type, with the time rounded up to whole hours. A daily cap (8 hours by default) stops the fee from growing past a set number of hours per day.
- **Lost tickets**: a vehicle can be found by plate number (ignoring case, spaces, and dashes), and a flat penalty (100 by default) is added to the fee.
- **Payment**: a checkout page like the ones on shopping websites. The attendant can take cash (with change), card (Visa), GCash, or PayMaya, and a summary shows the hours, the rate, and the total. A failed payment keeps the ticket open and the slot occupied so it can be retried. This is a demo checkout: no real money moves and no real payment service is called.
- **Receipts**: every payment gets a reference number (for example `SP-261123-T005`). Cash receipts show the cash received and the change. A receipt can be printed as an "Official receipt".
- **Gate simulation**: the entry gate opens when a vehicle is parked, and the exit gate opens only after a successful payment. Gates close after 15 seconds or when the vehicle has passed.
- **Slot release**: the slot is freed only after exit.

### Accounts and access
- **Sign-in with roles**: Administrator, Parking Attendant, and Driver, each with their own menu.
- **Secure passwords**: stored hashed, never as plain text, with a minimum length. Five wrong passwords in a row lock the account for 60 seconds.
- **Sessions**: a sign-in lasts 30 minutes. The session cookie is HttpOnly and SameSite=Strict.
- **Users page (administrator)**: create accounts, rename people, reset passwords, and delete accounts.
- **My account**: every user can change their name and password.

### Drivers
- **Driver page**: parked vehicles, the fee so far, payment by card, GCash, or PayMaya (cash is taken by the attendant), and saved plate numbers.
- **Payment history**: all of the driver's payments with a method filter and pages. A row opens the full receipt, which can be printed.
- **Reservations**: reserve a free slot for 30 minutes. The driver presses "I have arrived" when they reach the lot: the attendant is told, the slot is marked "Arrived", and it stays held for at least 10 more minutes. Unused reservations expire. Attendants can see and cancel them.
- **Notifications**: the bell in the top bar shows real events, such as reservations and accounts.

### Management and reports
- **Settings page (administrator)**: change slot rates, the daily cap, and the lost-ticket penalty, and add or remove parking slots. Everything is saved.
- **Tickets page**: search the parked vehicles by ticket, plate, or slot and filter them by vehicle type. The payments table can be searched by reference, ticket, plate, or slot, filtered by payment method and date range, and is shown in pages of 10.
- **Parking map and reports**: a color-coded slot map, plus a Reports page for the last 7, 30 or 90 days: revenue per day, busiest hours, revenue by slot type, payment methods, and parking duration. The page can print a full-page A4 report (summary, breakdowns, and every payment) and download the payments as a CSV file (opens in Excel).
- **Data persistence**: parked vehicles, payments, ticket numbers, settings, and accounts are saved to files and restored on startup.
- **Sign-in page**: an animated 3D parking lot built with the three.js library, which is included in the project so it works offline.
- **Light and dark mode**: switchable from the top bar.

---

## Technologies Used

| Layer | Technology |
|---|---|
| Backend | Java 17+ (built-in JDK `HttpServer`, no frameworks) |
| Frontend | HTML, CSS, and JavaScript (charts drawn as SVG; the sign-in scene uses three.js r160) |
| Data storage | Plain text files in `data/` |
| Tests | Plain Java test programs (no libraries) |
| Version control | Git and GitHub |

---

## OOP Concepts Applied

| Concept | Where it appears |
|---|---|
| Encapsulation | `ParkingSlot` keeps its occupied state private and changes it only through `occupy()` and `vacate()`. `PasswordHasher` is the only class that touches password hashing. |
| Inheritance and polymorphism | `Car`, `Motorcycle`, and `Truck` extend `Vehicle`. `GCashPayment` and `PayMayaPayment` extend the abstract `EWalletPayment`, while `CashPayment` and `CardPayment` implement `PaymentMethod` directly. `RegularSlot`, `HandicappedSlot`, and `VIPSlot` extend `ParkingSlot`. `Administrator`, `ParkingAttendant`, and `Driver` extend `User`, each with its own permissions. |
| Abstraction (interfaces) | `PaymentMethod`, `FeeStrategy`, `ParkingRepository`, and `UserRepository` let payments, fee rules, and storage be swapped without changing `ParkingLot`. |
| Strategy pattern | `FeeStrategy` with `HourlyFee` and `DailyCapFee`. |
| Decorator-style wrapping | `PenaltyFee` wraps any `FeeStrategy` and adds a flat penalty. |
| Factory pattern | `VehicleFactory`, `PaymentFactory`, `SlotFactory`, and `UserFactory` build objects from the values sent by the browser. |
| Repository pattern | `FileParkingRepository` and `FileUserRepository` keep file handling out of the business logic. |

---

## Software Design

### System architecture

SmartPark is a layered, client-server application. The browser pages talk to the Java server only through a JSON API, and the server code is split by responsibility.

```
Browser (HTML, CSS, JavaScript)
        |  HTTP + JSON, session cookie
        v
api/        HttpServer endpoints + AccessGuard (checks the role on every request)
        |
service/    ParkingLot, AuthService, UserDirectory, EventLog   (business rules)
        |
model/ fee/ payment/ gate/ user/ security/   (objects and rules)
        |
storage/    ParkingRepository, UserRepository  -->  files in data/
```

- **Presentation layer:** the pages in `source_code/SmartParking/web`.
- **API layer:** `api/` turns requests into calls on the services and checks permissions first.
- **Service layer:** `ParkingLot` holds the parking rules (assign a slot, compute the fee, take payment, release the slot).
- **Domain layer:** vehicles, slots, tickets, receipts, reservations, fee rules, payment methods, and users.
- **Storage layer:** repository interfaces hide how data is saved, so files could be replaced by a database.

### Design patterns

| Pattern | Class(es) | Why it is used |
|---|---|---|
| Strategy | `FeeStrategy`, `HourlyFee`, `DailyCapFee` | Fee rules can be changed or added without editing `ParkingLot`. |
| Decorator | `PenaltyFee` | Wraps any fee rule and adds the lost-ticket penalty. |
| Template Method | `EWalletPayment` with `GCashPayment`, `PayMayaPayment` | The parent fixes the payment steps, and each wallet only supplies its name. |
| Factory | `PaymentFactory`, `VehicleFactory`, `SlotFactory`, `UserFactory` | Objects are created from browser values in one place. |
| Repository | `FileParkingRepository`, `FileUserRepository` | File handling stays out of the business logic. |

### Object-oriented principles

See [OOP Concepts Applied](#oop-concepts-applied) for the full table. In short: **encapsulation** (private slot state), **inheritance** (`Vehicle`, `ParkingSlot`, `User`, `EWalletPayment`), **polymorphism** (any `PaymentMethod` or `FeeStrategy` is used the same way), and **abstraction** (interfaces for payments, fees, and storage).

SOLID in the code: **Open/Closed** (new fee rules and payment methods are new classes), **Dependency Inversion** (`ParkingLot` depends on `FeeStrategy` and `ParkingRepository`, not on concrete classes), **Single Responsibility** (separate classes for sign-in, sessions, password hashing, and the event log), and **Liskov Substitution** (every payment method and slot type can replace its parent).

### UML diagrams

The Use Case, Class, Sequence, and Activity diagrams are in [UML Diagrams](#uml-diagrams) below.

---

## Project Structure

```bash
smart-parking-management-system/
├── README.md
├── source_code/
│   └── SmartParking/
│       ├── src/
│       │   ├── api/         # web server, API endpoints, access guard
│       │   ├── app/         # WebMain (start here), sample data
│       │   ├── exception/   # custom exceptions
│       │   ├── fee/         # fee rules (hourly, daily cap, penalty)
│       │   ├── gate/        # entry and exit gate simulation
│       │   ├── model/       # vehicles, slots, tickets, receipts, reservations, factories
│       │   ├── payment/     # cash, card, GCash, and PayMaya payment
│       │   ├── security/    # access rules, password hashing, sessions
│       │   ├── service/     # parking lot, sign-in, user directory, event log
│       │   ├── storage/     # saving and loading to files
│       │   ├── tests/       # automated tests
│       │   └── user/        # Administrator, ParkingAttendant, Driver, roles, permissions
│       └── web/             # pages, styles, scripts, logo; vendor/ holds three.js and fonts
├── web_tests/               # browser tests for the web pages (Playwright)
├── data/                    # created when the system runs (not committed)
├── UML_diagrams/            # activity, class, sequence, and use case diagrams (.drawio.png and .drawio)
├── screenshots/             # pictures used in this README
└── .gitignore
```

---

## Installation and Setup Instructions

**Requirements:** JDK 17 or newer, and VS Code with the Extension Pack for Java (any Java IDE also works).

**Run in VS Code**
1. Open the repository folder in VS Code.
2. Open `source_code/SmartParking/src/app/WebMain.java` and click **Run** above `main`.
3. Write down the usernames and passwords printed in the terminal on the first run (see below).
4. Open http://localhost:8080 in a browser and sign in.
5. Stop the server with the red stop square in the terminal.

**Run from a terminal (PowerShell, in the repository folder)**
```bash
$files = Get-ChildItem -Recurse source_code\SmartParking\src -Filter *.java | ForEach-Object { $_.FullName }
javac -d out $files
java -cp out app.WebMain
```

### First run and accounts

On the first run the system creates three accounts and prints their passwords once in the terminal. The passwords are not saved as text and are not shown again.

| Username | Role |
|---|---|
| `admin` | Administrator |
| `attendant` | Parking Attendant |
| `driver` | Driver (sample plate `SAM 123`) |

Change the passwords on the **My account** page. If you lose them, stop the server, delete `data/users.txt`, and run again to get new ones. New drivers can also use **Create account** on the sign-in page.

### Saved data

The first run starts with sample data (8 slots, 3 parked vehicles, and 30 days of sample payment history). Everything is saved in the `data/` folder and loaded on the next start:

| File | Holds |
|---|---|
| `data/smartpark.txt` | Parked vehicles, payments, ticket numbers, prices, slots, and reservations |
| `data/users.txt` | Accounts (passwords are stored hashed) |

To go back to the sample data, stop the server, delete the files in `data/`, and run again. If a file is damaged, the system keeps a copy (`smartpark.broken.txt` or `users.broken.txt`) and starts fresh.

---

## Running the Tests

The tests are plain Java programs and need no libraries. From the repository folder (PowerShell):

```bash
$files = Get-ChildItem -Recurse source_code\SmartParking\src -Filter *.java | ForEach-Object { $_.FullName }
javac -d out $files
java -cp out tests.ParkingTests
java -cp out tests.SecurityTests
java -cp out tests.UserApiTests
java -cp out tests.DriverApiTests
java -cp out tests.ReservationTests
java -cp out tests.WebAccessTests
```

Each program prints the number of checks passed and failed. At the time of writing, all 749 checks pass.

| Test program | Covers |
|---|---|
| `ParkingTests` | Fees, fee rules, lost tickets, gates, slots, payments, factories, settings, saving and loading |
| `SecurityTests` | Password hashing, sessions, role permissions, lockout |
| `UserApiTests` | Creating, renaming, resetting, and deleting accounts; self-registration |
| `DriverApiTests` | The driver page: vehicles, fees, card, GCash and PayMaya payment, payment history, plate numbers |
| `ReservationTests` | Reserving slots, expiry, driver check-in, notifications |
| `WebAccessTests` | Which pages need a sign-in, cookie settings, file types |

### Browser tests

The web pages are tested too. 30 browser tests open the real pages and click through them: sign-in, parking a vehicle, paying with Cash, Card, GCash and PayMaya, driver reservations and check-in, the driver's own payment, and the Reports page. They use [Playwright](https://playwright.dev) and need Node.js.

```
cd web_tests
npm install
npx playwright install chromium
npm test
```

Each test file starts its own private server with sample data, so your real data is never changed. See `web_tests/README.md` for the details.

---

## UML Diagrams

There are four diagrams, one for each type, in the `UML_diagrams` folder. They were redrawn on November 24 from the current code. Each one has a picture (`.drawio.png`) and an editable file (`.drawio`) that opens in [diagrams.net](https://app.diagrams.net).

| Type | Picture | Editable file |
|---|---|---|
| Use Case | `Smart Parking - Usecase Diagram.drawio.png` | `Smart Parking - Usecase Diagram.drawio` |
| Class | `Smart Parking - Class Diagram.drawio.png` | `Smart Parking - Class Diagram.drawio` |
| Sequence | `Smart Parking - Sequence Diagram.drawio.png` | `Smart Parking - Sequence Diagram.drawio` |
| Activity | `Smart Parking - Activity Diagram.drawio.png` | `Smart Parking - Activity Diagram.drawio` |

What each one shows:

- **Use Case:** the administrator, attendant, driver, and the system, with what each can do.
- **Class:** users and security, the parking records, fee rules, payments (cash, card, GCash, PayMaya), and storage.
- **Sequence:** park a vehicle, reserve a slot, and pay and leave.
- **Activity:** one full visit in three lanes (driver, attendant, system), from sign in to leaving with a receipt.

The October drawings were replaced. Their Google Drive links are kept below.

```
Activity Diagram - https://drive.google.com/file/d/1qCvfWEacayVQOiDpiswt9HcmbSzh8mZ2/view?usp=sharing
Class Diagram - https://drive.google.com/file/d/1xnFcemooXX9RI9cOM4pxUOtNwubIkxb4/view?usp=drive_link
Sequence Diagram - https://drive.google.com/file/d/1nI1CPg_d7qLd5hFDEZWrF4E8xKmXwD2z/view?usp=drive_link
Usecase Diagram - https://drive.google.com/file/d/1fJ5VBUVPP-s7xM8wY9TlLhuA2bSJ6bVm/view?usp=drive_link
```

---

## Screenshots

| | |
|---|---|
| **Sign-in** (animated 3D lot)<br>![Sign-in](screenshots/01-login.png) | **Dashboard** (parking map and slot details)<br>![Dashboard](screenshots/02-dashboard.png) |
| **Vehicle entry** (ticket and gate)<br>![Vehicle entry](screenshots/03-vehicle-entry.png) | **Exit and payment** (checkout)<br>![Checkout](screenshots/04-checkout.png) |
| **Tickets and payments**<br>![Tickets](screenshots/05-tickets.png) | **Reports** (administrator and attendant)<br>![Reports](screenshots/06-reports.png) |
| **Settings** (administrator)<br>![Settings](screenshots/07-settings.png) | **Users** (administrator)<br>![Users](screenshots/08-users.png) |
| **Driver page** (reservations, plates, payments)<br>![Driver](screenshots/09-driver.png) | |

---

## Known Limitations

- **Demo payments only.** Card, GCash, and PayMaya are simulated. No real money moves and no payment service is called.
- **Gates and sensors are simulated** on screen. There is no hardware connection.
- **File storage, not a database.** Data is kept in text files in `data/`. This is fine for one lot but not for many users at once or many lots.
- **One server, one lot.** The system manages a single parking facility and runs on one machine without HTTPS.
- **Fees round up to whole hours**, and the daily cap is one rule for all slot types.
- **Browser support.** Tested in Chromium-based browsers. The sign-in scene needs WebGL.

---

## Future Improvements

- Store data in a database such as MySQL or PostgreSQL through a new repository class.
- Connect real payment gateways and a license-plate camera for automatic entry.
- Add an **Observer** (a `ParkingListener`) so the notification bell, email, and SMS react to parking events, and a **State** class for the gate.
- Support several lots and branches, and monthly passes for regular drivers.
- Add email or SMS reminders before a reservation expires.
- Add HTTPS and deploy the system online.

---

## Third-Party Files

- **three.js r160** (MIT license) in `web/vendor/three/`, used for the 3D sign-in page.
- **Inter** fonts (SIL Open Font License) in `web/vendor/fonts/`.
