# Expense Tracker Application

A full-stack expense tracking application with user authentication, built with Node.js, Express, MySQL, and vanilla HTML/CSS/JavaScript.

## Features

- User Registration and Login
- JWT Authentication
- Add, view, and delete expenses
- Filter expenses by category
- View total expenses and monthly statistics
- Responsive design
- Secure password hashing with bcryptjs

## Project Structure

```
WT Project/
├── frontend/
│   ├── index.html
│   ├── styles.css
│   └── script.js
└── backend/
    ├── config/
    │   └── database.js
    ├── routes/
    │   ├── auth.js
    │   └── expenses.js
    ├── server.js
    ├── package.json
    ├── .env
    └── .gitignore
```

## Prerequisites

- Node.js (v14 or higher)
- MySQL (v5.7 or higher)
- npm

## Backend Setup

1. Navigate to the backend folder:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure `.env` file with your MySQL credentials:
   ```
   DB_HOST=localhost
   DB_USER=root
   DB_PASSWORD=aditya111
   DB_NAME=expense_tracker
   DB_PORT=3306
   JWT_SECRET=your_jwt_secret_key_here
   PORT=5000
   ```

4. Start the backend server:
   ```bash
   npm start
   ```
   
   For development with auto-reload:
   ```bash
   npm run dev
   ```

The backend will run on `http://localhost:5000`

## Frontend Setup

1. Navigate to the frontend folder:
   ```bash
   cd frontend
   ```

2. Open `index.html` in a web browser or use a local server:
   ```bash
   # Using Python (if installed)
   python -m http.server 3000
   
   # Or using Node.js http-server
   npx http-server -p 3000
   ```

The frontend will be available at `http://localhost:3000`

## Database Setup

The database and tables are automatically created when you start the backend server for the first time. The following tables will be created:

- `users` - Stores user account information
- `expenses` - Stores expense records for each user

## API Endpoints

### Authentication
- `POST /api/auth/signup` - Register a new user
- `POST /api/auth/login` - Login user

### Expenses
- `GET /api/expenses` - Get all expenses for logged-in user
- `POST /api/expenses` - Add a new expense
- `DELETE /api/expenses/:id` - Delete a specific expense
- `DELETE /api/expenses/delete-all` - Delete all expenses for a user

## Usage

1. Start the backend server
2. Open the frontend in a browser
3. Sign up for a new account or login with existing credentials
4. Add expenses by filling in the form
5. View all your expenses in the table
6. Filter expenses by category or delete individual/all expenses

## Technology Stack

### Frontend
- HTML5
- CSS3 (with Flexbox and Grid)
- Vanilla JavaScript (ES6+)
- Fetch API for HTTP requests

### Backend
- Node.js
- Express.js
- MySQL2 (with connection pooling)
- JWT (JSON Web Tokens)
- bcryptjs (password hashing)
- CORS

## Security Features

- Passwords are hashed using bcryptjs
- JWT tokens for session management
- Token expiration (7 days)
- User authentication on API endpoints
- SQL injection prevention with parameterized queries

## Future Enhancements

- Add expense categories with custom colors
- Expense reports and analytics
- Budget limits and notifications
- Export expenses to CSV
- Recurring expenses
- Multi-currency support
- Mobile app version

## License

ISC

## Support

For issues or questions, please check the code comments or review the API structure.
