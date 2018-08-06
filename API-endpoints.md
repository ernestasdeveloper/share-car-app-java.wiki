* `GET /api/trips?status={status}&driver={driver_id}`:
  * Get list of all Trips
  * Filter by status and/or driver(if provided)
  * Status: `SCHEDULED`, `CANCELLED` or `SUCCESSFUL`
  * Response: `{id, route, status, dateTime, driver_firstname, driver_lastname}`
* `GET /api/trips/{id}`
  * Get single Trip
  * Response: `{id, route, status, dateTime, driver_id, driver_firstname, driver_lastname}`
* `POST /api/trips`
  * Create new Trip
  * Request: `{route, dateTime, driver}`
* `GET /api/rides?status={status}&passenger={passenger_id}&trip={trip_id}`
  * Get list of Rides
  * Tied to LazyRideView
  * All arguments optional
  * Response: `{id, status, passenger_id, trip_id, driver_firstname, driver_lastname}`
* `GET /api/rides/{id}`
  * Get single Ride
  * Tied to RideView
  * Response: `{id, status, passenger_id, passenger_firstname, passenger_lastname, trip_id, driver_firstname, driver_lastname}`
* `POST /api/rides`
  * Create a new Ride request
  * Request: `{passenger, trip}`
  * Ride status set to `REQUEST_PENDING`
* `PUT /api/rides/{id}`
  * Update status of Ride
  * Request: `{status}`
* `PUT /api/trips/{id}`
  * Update status of Trip
  * Request: `{status}`
* `PATCH /api/trips/{id}`
  * Update status, date time or route of Trip
* `POST /api/users`
  * Create a new User
  * Request: `{firstName, lastName, email, phoneNo}`
* `GET /api/users/{id}`
  * Get User information
  * Response: `{id, firstName, lastName, email, phoneNo}`