# WanderLust - Travel Listing Application

WanderLust is a web application for browsing and managing travel accommodation listings. Users can create an account, publish a listing with an image and location, view listing details on a map, and leave reviews.

## Features

- **Browse Listings:** View available accommodation listings.
- **Listing Details:** View a listing's description, nightly price, location, country, owner, image, and reviews.
- **User Accounts:** Sign up, log in, and log out using Passport local authentication.
- **Create Listings:** Signed-in users can add a title, description, price, location, country, and image.
- **Manage Your Listings:** Listing owners can edit or delete their own listings.
- **Image Uploads:** Store listing images with Cloudinary.
- **Location Maps:** Geocode listing locations and display them with Mapbox.
- **Reviews:** Signed-in users can add a review with a 1-5 star rating and a comment. Review authors can delete their own reviews.
- **Validation and Access Checks:** Validate listing and review submissions with Joi and protect listing and review actions with authorization middleware.
- **Flash Messages:** Display success and error messages after user actions.
- **Persistent Sessions:** Store login sessions in MongoDB.

The destination search field and category labels are currently part of the interface, but search and category filtering are not implemented. Reservations and payments are not currently supported.

## Tech Stack

| Technology | Purpose |
|---|---|
| Node.js 22.18.0 | JavaScript runtime |
| Express 4 | Web server and routing |
| MongoDB and Mongoose | Database and data models |
| EJS and EJS-Mate | Server-rendered pages and layouts |
| Passport.js | Local user authentication |
| Express-Session and Connect-Mongo | User sessions stored in MongoDB |
| Joi | Form data validation |
| Multer and Cloudinary | Listing image uploads and storage |
| Mapbox SDK | Location geocoding |
| Mapbox GL JS | Listing maps in the browser |
| Bootstrap, CSS, and JavaScript | User interface and browser behavior |

## Project Structure

```text
WanderLust/
├── app.js                 # Express app setup, database, sessions, and middleware
├── cloudConfig.js         # Cloudinary image storage setup
├── controllers/           # Listing, review, and user request handlers
├── init/                  # Sample listing data and database initialization
├── middleware.js          # Authentication, authorization, and validation middleware
├── models/                # Mongoose models for listings, reviews, and users
├── public/
│   ├── css/               # Application and rating styles
│   └── js/                # Map and browser-side JavaScript
├── routes/                # Listing, review, and user routes
├── schema.js              # Joi validation schemas
├── utlis/                 # Async wrapper and custom Express error class
└── views/
    ├── Listings/          # Listing pages and error page
    ├── includes/          # Shared navigation, footer, and flash messages
    ├── layouts/           # Shared EJS layout
    └── users/             # Signup and login pages
```

## Installation and Setup

Follow these steps to run WanderLust locally.

### 1. Clone the repository

```bash
git clone https://github.com/Ranjita0017/WanderLust.git
```

### 2. Navigate to the project directory

```bash
cd WanderLust
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file in the project root and provide your MongoDB, session, Cloudinary, and Mapbox settings:

```env
ATLASDB_URL=your_mongodb_connection_string
SECRET=your_session_secret
CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret
MAP_TOKEN=your_mapbox_access_token
```

Replace the example values with your own credentials. Keep `.env` private and do not commit real secrets.

### 5. Start the application

```bash
node app.js
```

The server listens on port `8080`. Open [http://localhost:8080/listings](http://localhost:8080/listings) in your browser.

## API and Service Integrations

### Mapbox

WanderLust uses the Mapbox geocoding service to convert a listing's location into coordinates. The listing detail page uses those coordinates to show a map and marker. Set `MAP_TOKEN` to a valid Mapbox access token to use these features.

### Cloudinary

Listing image uploads are sent to Cloudinary. Set `CLOUD_NAME`, `CLOUD_API_KEY`, and `CLOUD_API_SECRET` to your Cloudinary credentials.

### MongoDB

Listings, reviews, users, and session data are stored in MongoDB. Set `ATLASDB_URL` to the connection string for your database.

## Using the App

1. Browse available listings from the listings page.
2. Sign up or log in to create a listing or submit a review.
3. Open a listing to view its details, reviews, and map location.
4. Manage listings you own from the listing detail page.
5. Delete reviews that you authored.

## Application Preview

<!-- Add screenshots of the listings page and listing detail page here. -->

## Future Improvements

- Implement destination search and listing category filters.
- Add sorting and pagination to listing results.
- Add saved listings or wishlists for signed-in users.
- Add amenities, guest capacity, and multiple images to listings.
- Add booking requests and availability management.
- Add payment support after the booking flow is in place.
- Show average rating and review count on listing cards.
- Allow review authors to edit their reviews.
- Improve mobile layouts and add clearer loading and error states.

## Author

**Ranjita Das**

GitHub: [Ranjita0017](https://github.com/Ranjita0017)

---

If you like this project, feel free to star the repository!

## License

The `package.json` file declares the ISC license.
