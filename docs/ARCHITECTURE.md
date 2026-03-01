# Architecture

## Overview
The application follows a layered object model where booking behavior is composed from three functional areas:
1. flight/user hierarchy
2. meal preference management
3. special requirement management

`ReservationSystem` combines all three via multiple inheritance.

## Inheritance Model

### Multilevel Inheritance
`User -> Airplane -> FlightSchedule`

- `User` handles profile/login information.
- `Airplane` extends `User` with airplane metadata and ticket price.
- `FlightSchedule` extends `Airplane` with route and timing.

### Multiple Inheritance
`ReservationSystem : FlightSchedule, MealOption, SpecialRequirement`

This design allows `ReservationSystem` to access:
- user ID and profile methods (through `FlightSchedule` chain)
- meal selection data (`MealOption`)
- special assistance data (`SpecialRequirement`)

## Runtime Flow
1. User logs in and creates profile.
2. Flight and airplane details are entered.
3. Meal and assistance preferences are optionally selected.
4. Reservation is created and invoice-like booking details are printed.
5. Reservation may be cancelled.

## Design Decisions
- Inheritance was preserved to align with course objectives on OOP concepts.
- Console-based interaction was retained for simplicity and traceability.
- IDs use pseudo-random generation for demonstration only.

## Assumptions Added During Documentation
These were not explicitly formalized in the original report and are now documented:
- Compiler standard is C++17.
- Date/time fields are stored as text input.
- All data is session-scoped and non-persistent.
- Program is a teaching/demo artifact, not production software.
