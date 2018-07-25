* `GET /api/trips?status={status}`:
- Get list of all Trips
- Filter by status (if provided)
- Status: `SCHEDULED`, `CANCELLED` or `SUCCESSFUL`
- Response: `{id, route, status, dateTime, driver}`
* `GET /api/trips/{id}`
- Get single Trip
- Response: `{id, route, status, dateTime, driver}`
* `POST /api/trips`
- Create new Trip
- Request: `{route, dateTime, driver}`
* `GET /api/rides?status={status}?passenger={passenger}?trip={trip}`
- Get list of Rides
- All arguments optional
- Request: `{status?, passenger?, trip?}`
* `GET /api/rides/{id}
- Get single Ride
- Response: `{id, passenger, trip}'