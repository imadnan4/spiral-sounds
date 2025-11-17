# 🎵 Spiral Sounds

A classic online vinyl record store built with Node.js, Express, and SQLite. Browse and purchase vintage vinyl records with a clean, modern interface.

![Spiral Sounds](image.png)

##  Features

- **Product Catalog**: Browse a curated collection of vinyl records
- **Genre Filtering**: Filter products by music genre
- **Search Functionality**: Search for records by title, artist, or genre
- **User Authentication**: Secure signup and login system with session management
- **Shopping Cart**: Add items to cart and manage your purchases
- **User Profile**: Access your account information

##  Tech Stack

- **Backend**: Node.js, Express.js
- **Database**: SQLite3
- **Session Management**: express-session
- **Authentication**: bcryptjs for password hashing
- **Validation**: validator.js
- **Frontend**: Vanilla JavaScript, HTML5, CSS3

##  Installation

### Prerequisites

- Node.js (v14 or higher)
- npm

### Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd s03ir7pim0
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Rebuild native modules** (if running on WSL or after moving the project)
   ```bash
   npm rebuild sqlite3
   ```

4. **Start the server**
   ```bash
   npm start
   ```

5. **Access the application**
   
   Open your browser and navigate to:
   ```
   http://localhost:8000
   ```

##  Project Structure

```
.
├── server.js                 # Main server entry point
├── package.json             # Project dependencies
├── database.db              # SQLite database
├── controllers/             # Route controllers
│   ├── authController.js    # Authentication logic
│   ├── cartController.js    # Shopping cart logic
│   ├── meController.js      # User profile logic
│   └── productsController.js # Product catalog logic
├── routes/                  # API routes
│   ├── auth.js             # Authentication routes
│   ├── cart.js             # Cart routes
│   ├── me.js               # User profile routes
│   └── products.js         # Product routes
├── middleware/              # Express middleware
│   └── requireAuth.js      # Authentication middleware
├── db/                     # Database configuration
│   └── db.js               # Database connection
└── public/                 # Static frontend files
    ├── index.html          # Home page
    ├── login.html          # Login page
    ├── signup.html         # Signup page
    ├── cart.html           # Shopping cart page
    ├── css/                # Stylesheets
    └── js/                 # Client-side JavaScript
```

##  API Endpoints

### Products
- `GET /api/products` - Get all products (supports `?genre=` and `?search=` query params)
- `GET /api/products/genres` - Get all available genres

### Authentication
- `POST /api/auth/signup` - Create a new user account
- `POST /api/auth/login` - Log in to an existing account
- `POST /api/auth/logout` - Log out the current user
- `GET /api/auth/me` - Get current user information

### Shopping Cart
- `GET /api/cart` - Get items in the current user's cart
- `POST /api/cart` - Add an item to the cart
- `DELETE /api/cart/:id` - Remove an item from the cart

##  Environment Variables

You can optionally set the following environment variable:

- `SPIRAL_SESSION_SECRET` - Session secret for cookie encryption (defaults to a fallback value)

Example:
```bash
export SPIRAL_SESSION_SECRET="your-secret-key"
npm start
```

##  Features in Detail

### Authentication System
- Secure password hashing using bcryptjs
- Session-based authentication
- Protected routes requiring login

### Product Management
- Dynamic genre filtering
- Real-time search across title, artist, and genre
- Responsive product grid layout

### Shopping Cart
- Add/remove items
- Persistent cart data (tied to user session)
- Cart summary display

##  Development

The server runs on port `8000` by default. The application uses ES modules (`"type": "module"` in package.json).

### Running in Development Mode

```bash
npm start
```

The server will automatically log:
```
Server running at http://localhost:8000
```

##  Notes

- The database (`database.db`) is created automatically when the server starts
- All passwords are hashed before storage
- Sessions are configured with httpOnly cookies for security
- Static files are served from the `public/` directory

##  Author

**Adnan Ahmad**

##  License

ISC

---

**Spiral Sounds** - The best in vinyl 🎵