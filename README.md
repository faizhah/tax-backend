# TaxPal Backend API

Backend service for the TaxPal application, responsible for user management and income tracking for tax calculation purposes.

## 🚀 Tech Stack
- Node.js
- Express.js
- MongoDB
- Mongoose
- Nodemon
- dotenv

## 📦 Installation & Setup

1. Clone the repository
git clone <repository-url>

2. Install dependencies
npm install

3. Create environment variables
Create a `.env` file using the example below:

PORT=5000
MONGO_URI=your_mongodb_connection_string
NODE_ENV=development

4. Start the server
npm run dev

Server will run on:
http://localhost:5000

---

## 📌 API Endpoints

### Users
| Method | Endpoint | Description |
|------|---------|-------------|
| POST | /api/users | Create new user |
| GET | /api/users | Get all users |
| GET | /api/users/:id | Get user by ID |
| PUT | /api/users/:id | Update user |
| DELETE | /api/users/:id | Delete user |

### Income
| Method | Endpoint | Description |
|------|---------|-------------|
| POST | /api/income | Create income |
| GET | /api/income/:userId | Get user's income |
| GET | /api/income/:userId/summary/:taxYear | Get income summary |
| PUT | /api/income/:id | Update income |
| DELETE | /api/income/:id | Delete income |

---

## 🧪 Development
- Nodemon is enabled for hot reload
- MongoDB is required
- Environment-based configuration supported

---

## 📂 Project Structure
controllers/
models/
routes/
server.js

---

## 👨‍💻 Author
Ayoade Faizhah Kehinde


