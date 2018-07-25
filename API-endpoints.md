* `GET /api/trips?status={status}`:
  * Get list of all Trips
  * Filter by status (if provided)
  * Status: `SCHEDULED`, `CANCELLED` or `SUCCESSFUL`
  * Response: `{id, route, status, dateTime, driver}`
* `GET /api/trips/{id}`
  * Get single Trip
  * Response: `{id, route, status, dateTime, driver}`
* `POST /api/trips`
  * Create new Trip
  * Request: `{route, dateTime, driver}`
* `GET /api/rides?status={status}?passenger={passenger}?trip={trip}`
  * Get list of Rides
  * All arguments optional
  * Request: `{status?, passenger?, trip?}`
* `GET /api/rides/{id}`
  * Get single Ride
  * Response: `{id, passenger, trip}`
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