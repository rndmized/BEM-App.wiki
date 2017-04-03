## The Server

The server has been developed following the MEAN stack (see [Architecture](https://github.com/rndmized/BEM-App/wiki/Architecture)). The server application is built on top the ExpressJs module/framework, using Mongoose to connect and interact with mongo.

The server side provides a set of routes where the http requests are handled and returns the adequate response while performs the required tasks to grant the client requests.

### Available routes

***

| Route               | Type          | Function      | Parameters Required |
| --------------------| :-----------: |-------------| ------------------|
| '/user'      | POST          | Adds new User to the database      |  [See User in Database Design](https://github.com/rndmized/BEM-App/wiki/Database-Design)|
| '/users'      | GET | Returns a list of all users in the database  | No Parameters. [Testing Route] |
| '/user'      | DELETE | Removes User from the database      |  User ID|
| '/find/:username'     | GET        | Returns user with a given username from database      |  User's username|
| '/login'     | POST | Check if provided username and password match any document in the user collection. Returns User's details     |  User's username and password|
| '/book'     | POST | Inserts new booking in database.      |  User's username, and Booking Details: Location, Service, Date, Time, Margin Time, Travel  Time |
| '/bookings/:username'      | GET| Returns bookings from the database for a user. Executes a function that updates bookings status.     |  User's username|
| '/findSalon/:salonID'      | GET | Returns salon details for given Salon.      |  Salon ID|
| '/acceptOffer'      | POST | Sets selected salon of a booking to a given salon.      |  Candidate Salon(Salon ID, Booking ID, Price)|
| '/postReview'      | PUT | Adds a review to a salon.      |  Booking ID, Salon ID and Review(Rating and Review)|
| '/addSalon'      | POST| Adds new Salon to database.      |  [See Salon in Database Design](https://github.com/rndmized/BEM-App/wiki/Database-Design)|
