# WanderLust

WanderLust is a full-stack web application for browsing and managing travel accommodation listings. Users can create accounts, add listings with photos, view listing locations on a map, and leave reviews.

## Features

- Browse available listings and view individual listing details
- Register, log in, and log out using Passport.js local authentication
- Create listings with a title, description, price, location, country, and image
- Edit or delete listings you own
- Upload listing images to Cloudinary
- View listing locations using Mapbox geocoding and maps
- Add rated reviews to listings
- Delete reviews you authored
- Validate listing and review submissions with Joi
- Receive success and error messages through flash notifications
- Store login sessions in MongoDB
- Protect listing and review actions with access checks

## Tech stack

- **Runtime:** Node.js 22.18.0
- **Server:** Express 4
- **Database:** MongoDB with Mongoose
- **Templates:** EJS and EJS-Mate
- **Authentication:** Passport.js, Passport-Local, Passport-Local-Mongoose
- **Sessions:** Express-Session and Connect-Mongo
- **Image uploads:** Multer and Cloudinary
- **Maps and geocoding:** Mapbox SDK
- **Validation:** Joi
- **UI:** Bootstrap, HTML, CSS, and client-side JavaScript

## Requirements

- Node.js 22.18.0
- A MongoDB connection string
- Cloudinary credentials for listing image uploads
- A Mapbox access token for location geocoding and maps

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Ranjita0017/WanderLust.git
   ```

2. Go to the project directory:

   ```bash
   cd WanderLust
   ```

3. Install the dependencies:

   ```bash
   npm install
   ```

4. Create a `.env` file in the project root and add the following variables:

   ```env
   ATLASDB_URL=your_mongodb_connection_string
   SECRET=your_session_secret
   CLOUD_NAME=your_cloudinary_cloud_name
   CLOUD_API_KEY=your_cloudinary_api_key
   CLOUD_API_SECRET=your_cloudinary_api_secret
   MAP_TOKEN=your_mapbox_access_token
   ```

   Replace each example value with your own credentials. Keep `.env` private and do not commit real secrets.

5. Start the application:

   ```bash
   node app.js
   ```

6. Open [http://localhost:8080/listings](http://localhost:8080/listings) in your browser.

## Using the app

- Browse listings from the listings page.
- Sign up or log in to create a listing or review.
- Open a listing to see its details, reviews, and map location.
- Listing owners can edit or delete their own listings.
- Review authors can delete their own reviews.

## Project structure

```text
WanderLust/
├── app.js                 # Express app setup, database, sessions, and middleware
├── cloudConfig.js         # Cloudinary image storage setup
├── controllers/           # Listing, review, and user request handlers
├── init/                  # Sample listing data and database initialization
├── middleware.js          # Authentication, authorization, and validation middleware
├── models/                # Mongoose models for listings, reviews, and users
├── public/                # CSS and browser-side JavaScript
├── routes/                # Listing, review, and user routes
├── schema.js              # Joi validation schemas
├── utlis/                 # Async wrapper and custom Express error class
└── views/                  # EJS pages, layouts, and shared includes
```

## Database initialization

The repository includes sample listing data and an initialization script in the `init/` directory. Configure `ATLASDB_URL` in `.env` before running any database initialization code.

## Available scripts

The `package.json` file does not currently define a start or development script. Start the application with:

```bash
node app.js
```

## Author

**Ranjita** — [@Ranjita0017](https://github.com/Ranjita0017)

## License

This repository declares the ISC license in `package.json`.
