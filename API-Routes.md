# Users:

**POST** `/api/users`

> Creates a new user when they sign up

**GET** `/api/users/:userId`

> Reads a user's information by ID

**PUT** `/api/users/:userId`

> Updates a user's information by ID

**DELETE** `/api/users/:userId`

> Deletes a user by ID

# Animals:

**GET** `/api/animals`

> Fetches data for all animals

**GET** `/api/animals/:animalId`

> Fetches data for a specific animal

# Regions:

**GET** `/api/regions`

> Fetches data for all regions

**GET** `/api/animals/:regionId`

> Fetches data for a specific region

# Comments:

**POST** `/api/comments`

> Creates a new comment for an animal article or live sighting

**GET** `/api/animals/:animalId/comments`

> Fetches data for all comments on an animal article

**PUT** `/api/comments/:commentId`

> Updates a user's comment on an animal article or live sighting

**DELETE** `/api/comments/:commentId`

> Deletes a user's comment  on an animal article or live sighting

# User Suggestions:

**POST** `/api/suggestions`

> Creates a new suggestion 

**GET** `/api/suggestions`

> Fetches data for all suggestions

**GET** `/api/users/:userId/suggestions/:suggestionId`

> Fetches data for all of a user's suggestions

**PUT** `/api/users/:userId/suggestions/:suggestionId`

> Updates a user's suggestion

**DELETE** `/api/users/:userId/suggestions/:suggestionId`

> Deletes a user's suggestion

# Live Sightings:

**POST** `/api/regions/:regionId/sightings`

> Creates a new sighting on a region

**GET** `/api/regions/:regionId/sightings`

> Fetches data for all sightings from a region

**GET** `/api/regions/:regionId/sightings/:sightingId`

> Fetches data for a specific sighting from a region

**PUT** `/api/users/:userId/sightings/:sightingId`

> Updates a user's sighting 

**DELETE** `/api/users/:userId/sightings/:sightingId`

> Deletes a user's sighting
