# Class Reference

## `User`
Purpose: user profile and authentication inputs.

Key members:
- `int userId`
- `string username`
- `string email`
- `string password`
- `string contact`

Methods:
- `createProfile()`
- `updateProfile()`
- `viewProfile() const`
- `logIn()`
- `getUserId() const`

## `Airplane` (inherits `User`)
Purpose: stores airplane and ticket details.

Key members:
- `int airplaneId`
- `string modelName`
- `int price`
- `string area`
- `string flightDate`

Methods:
- `addAirplane()`
- `viewList() const`
- `getPrice() const`

## `FlightSchedule` (inherits `Airplane`)
Purpose: route and timing details for a flight.

Key members:
- `string arrival`
- `string departure`
- `string origin`
- `string destination`
- `string flightNo`

Methods:
- `addSchedule()`
- `viewSchedule() const`
- `getFlightNo() const`

## `MealOption`
Purpose: captures meal preferences.

Key members:
- `int mealId`
- `int mealType`
- `string meal`

Methods:
- `addMeal()`
- `getMealId() const`

## `SpecialRequirement`
Purpose: captures assistance requirements.

Key members:
- `int reqId`
- `string requirement`

Methods:
- `viewRequirements() const`
- `addRequirement()`
- `getReqId() const`

## `ReservationSystem` (inherits `FlightSchedule`, `MealOption`, `SpecialRequirement`)
Purpose: orchestrates complete booking lifecycle.

Key members:
- `int reservationId`
- `int seatNumber`
- `int totalPrice`
- `string bookingDate`
- `string bookingTime`
- `bool isConfirmed`

Methods:
- `makeBooking()`
- `viewBooking() const`
- `cancelBooking()`
