# 🏨 Zathura - A full-stack accommodation booking platform 

A full-stack, production-ready accommodation booking platform built with Node.js, Express.js, and MongoDB. Zathura features modern web development practices and comprehensive functionality for property listings, user authentication, and booking management.

![Node.js](https://img.shields.io/badge/Node.js-v22.14.0-green)
![Express.js](https://img.shields.io/badge/Express.js-v5.1.0-orange)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-blue)
![EJS](https://img.shields.io/badge/EJS-v3.1.10-yellow)

**Live Demo:** [https://zathura.onrender.com](https://zathura.onrender.com) 
<div align="left">

<img src="https://visitor-badge.laobi.icu/badge?page_id=Atryee-Chatterjee.Zathura" alt="Repo Views"/>

</div>


## ✨ Features

### 🔐 Authentication & User Management
- **User Registration & Login** - Secure password authentication using Passport.js
- **Session Management** - Persistent sessions stored in MongoDB with 7-day expiration
- **User Profiles** - Personalized user experience with profile management and user initials as avatar
- **Password Security** - Encrypted password storage with Passport-local-mongoose
- **Flash Notifications** - Real-time feedback with custom slide-in notifications

### 🏡 Property Listings
- **Create Listings** - Upload property details with high-resolution images via Cloudinary
- **Edit Listings** - Modify existing property information and details
- **Delete Listings** - Remove properties with owner verification
- **Property Categories** - 11 diverse categories:
  
  | | | |
  |---|---|---|
  | 🔥 Trending | 🛏️ Rooms | 🏙️ Iconic Cities |
  | ⛰️ Mountains | 🏰 Castles | 🏊 Amazing Pools |
  | ⛺ Camping | 🐄 Farms | ❄️ Arctic |
  | 🛖 Domes | 🚤 Boats | |

- **Rich Property Details** - Title, description, location, price, images, and geographic coordinates

### 🔍 Search & Filtering
- **Location Search** - Find properties by city, country, or region (case-insensitive)
- **Category Filtering** - Filter by property types with visual icons
- **Combined Filters** - Search and filter simultaneously for precise results
- **All Button** - Reset category filters and show all listings
- **Real-Time Results** - Instant property matching with average ratings displayed

### 📅 Booking System
- **Smart Booking** - Select check-in/check-out dates and guest count
- **Automatic Price Calculation** - Total cost calculated based on nightly rate × number of nights
- **Dynamic Pricing** - Real-time updates when dates change
- **Booking Confirmation** - Instant confirmation with booking details
- **Prevent Self-Booking** - Validation to prevent users from booking their own listings
- **Trip Management** - Dedicated trips page to view upcoming and past bookings
- **Cancellation Policy** - Cancel bookings with confirmation (24-hour window)

### ⭐ Reviews & Ratings
- **User Reviews** - Authenticated users can leave detailed comments
- **Rating System** - Comprehensive 1-5 star rating functionality with visual stars
- **Average Ratings** - Automatic calculation and display of property averages
- **Review Count** - See how many reviews each property has received
- **Review Management** - Delete your own reviews from profile page
- **Profile Integration** - All user reviews displayed on profile page

### ❤️ Wishlist Feature
- **Save Favorites** - Add properties to your personal wishlist with one click
- **Quick Access** - View all saved properties in one dedicated page
- **Wishlist Management** - Remove properties directly from wishlist
- **Visual Feedback** - Heart icon toggles between regular and solid
- **Persistence** - Wishlist data saved across sessions in database

### 🗺️ Interactive Maps
- **Mapbox Integration** - Interactive maps showing exact property locations
- **GeoJSON Support** - Geographic coordinates for accurate positioning
- **Location Visualization** - Visual representation of property neighborhoods
- **Show Page Maps** - Dedicated map section on each listing

### 📱 Responsive UI & UX
- **Mobile-First Design** - Fully responsive for all devices
- **Intuitive Navigation** - Easy-to-use menus with hamburger on mobile
- **Custom Notifications** - Beautiful slide-in toast notifications
- **No Listings Found** - Friendly empty states with helpful messages
- **Loading States** - Smooth transitions and visual feedback
- **Modern Styling** - Airbnb-inspired design with Plus Jakarta Sans font

### 👤 User Profiles
- **Profile Page** - Dedicated page showing user information
- **Review History** - All reviews written by the user displayed
- **Wishlist Preview** - Quick view of saved listings
- **Profile Circle** - User initial displayed in black circle
- **Member Since** - Track when user joined the platform

---

## 🛠️ Tech Stack

### Backend
| Technology | Version | Purpose |
|------------|---------|---------|
| **Node.js** | v22.14.0 | JavaScript runtime environment |
| **Express.js** | v5.1.0 | Web application framework |
| **Express-session** | - | Session management middleware |
| **Method-override** | - | HTTP method override support |

### Database
| Technology | Version | Purpose |
|------------|---------|---------|
| **MongoDB Atlas** | - | Cloud NoSQL database |
| **Mongoose** | v8.13.2 | MongoDB object data modeling |
| **Connect-mongo** | v6.0.0 | MongoDB session store |

### Authentication & Security
| Technology | Version | Purpose |
|------------|---------|---------|
| **Passport.js** | v0.7.0 | Authentication middleware |
| **Passport-local** | - | Local authentication strategy |
| **Passport-local-mongoose** | v8.0.0 | Mongoose integration |
| **Bcrypt** | - | Password hashing and encryption |
| **Connect-flash** | - | Flash message support |

### Frontend & Templating
| Technology | Version | Purpose |
|------------|---------|---------|
| **EJS** | v3.1.10 | Templating engine |
| **EJS-mate** | v4.0.0 | Layouts and partials support |
| **Bootstrap 5** | - | CSS framework |
| **Font Awesome 6** | - | Icons |
| **Custom CSS** | - | Responsive styling |
| **Client-side JavaScript** | - | Interactive UI features |

### Mapping & Geolocation
| Technology | Version | Purpose |
|------------|---------|---------|
| **Mapbox SDK** | v0.16.1 | Interactive maps |
| **Mapbox GL** | v2.15.0 | Map rendering |
| **GeoJSON** | - | Geographic data formatting |

### File & Image Management
| Technology | Version | Purpose |
|------------|---------|---------|
| **Multer** | v2.0.1 | File upload handling |
| **Multer-storage-cloudinary** | v4.0.0 | Cloudinary storage integration |
| **Cloudinary** | v1.21.0 | Cloud image hosting and optimization |

### Data Validation
| Technology | Version | Purpose |
|------------|---------|---------|
| **Joi** | v17.13.3 | Schema validation |

### Development Tools
| Technology | Version | Purpose |
|------------|---------|---------|
| **dotenv** | v17.0.1 | Environment variable management |
| **Nodemon** | v3.1.9 | Development auto-restart |
| **Git** | - | Version control |

---

## 📁 Project Structure

```
zathura/
├── models/                  # Database schemas
│   ├── listing.js          # Property listing schema
│   ├── booking.js          # Booking schema
│   ├── review.js           # Review & rating schema
│   └── user.js             # User account schema
├── controllers/            # Business logic
│   ├── listings.js         # Listing operations
│   ├── bookings.js         # Booking management
│   ├── reviews.js          # Review operations
│   ├── wishlists.js        # Wishlist operations
│   ├── users.js            # User authentication
│   └── profile.js          # User profile management
├── routes/                 # API endpoints
│   ├── listing.js          # Listing routes
│   ├── booking.js          # Booking routes
│   ├── review.js           # Review routes
│   ├── user.js             # Auth routes
│   ├── wishlist.js         # Wishlist routes
│   └── profile.js          # Profile routes
├── views/                  # EJS templates
│   ├── listings/           # Property listing pages
│   ├── users/              # User pages (login, signup, bookings)
│   ├── layouts/            # Layout templates
│   └── includes/           # Reusable components (navbar, footer)
├── public/                 # Static assets
│   ├── css/                # Stylesheets
│   ├── js/                 # Client-side scripts
│   │   ├── map.js         # Mapbox integration
│   │   └── script.js      # General scripts
│   └── image/              # Static images
├── utils/                  # Utility functions
│   ├── ExpressError.js    # Custom error class
│   └── wrapAsync.js       # Async error handler
├── init/                   # Database initialization
│   └── data.js            # Sample data
├── app.js                  # Main application file
├── middleware.js           # Custom middleware
├── schema.js               # JOI validation schemas
├── cloudConfig.js          # Cloudinary configuration
└── package.json            # Dependencies
```

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** (v22.14.0 or higher)
- **npm** or **yarn** package manager
- **MongoDB Atlas** account (or local MongoDB)
- **Cloudinary** account for image management
- **Mapbox** API key for maps

### Installation

#### 1. Clone the Repository
```bash
git clone https://github.com/Atryee-Chatterjee/Zathura.git
cd zathura
```

#### 2. Install Dependencies
```bash
npm install
```

#### 3. Environment Setup

Create a `.env` file in the root directory:

```env
# Database Configuration
ATLASDB_URL=mongodb+srv://<username>:<password>@cluster.mongodb.net/zathura
NODE_ENV=production

# Session Management
SECRET=your-secret-key-for-sessions-min-32-characters

# Cloudinary Configuration (Image Storage)
CLOUDINARY_NAME=your-cloudinary-name
CLOUDINARY_KEY=your-cloudinary-api-key
CLOUDINARY_SECRET=your-cloudinary-api-secret

# Mapbox Configuration (Maps)
MAP_TOKEN=your-mapbox-public-token

#### 4. Obtain API Keys

- **MongoDB Atlas**: https://www.mongodb.com/cloud/atlas
  - Create a cluster and get your connection string
  - Whitelist Render's IPs: 44.233.151.27, 35.160.120.126, 34.211.200.85

- **Cloudinary**: https://cloudinary.com/
  - Sign up and get your Cloud Name, API Key, and API Secret

- **Mapbox**: https://www.mapbox.com/
  - Create an account and generate a public access token

#### 5. Start the Server

```bash
# Development
nodemon app.js

# Production
node app.js
```

Server will run on: **http://localhost:8080**


---
## 👩‍💻 Meet the Developer

<table>
<tr>
<td align="center">

### ATRYEE CHATTERJEE

<img src="https://github.com/Atryee-Chatterjee.png" width="150px" style="border-radius:50%" />

<br>

<a href="https://www.linkedin.com/in/atryee-chatterjee/">LinkedIn</a> • <a href="https://github.com/Atryee-Chatterjee">GitHub</a> • <a href="mailto:atryeechatterjee31@gmail.com">Email</a>
<br>

**Full Stack Developer** 

</td>
</tr>
</table>

---


## ⭐ Support

If you found this project helpful, please give it a star on GitHub!
<br>
**Live Demo:** [https://zathura.onrender.com](https://zathura.onrender.com) 

**Made with ❤️ by Atryee**

