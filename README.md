# ✈️ AeroFlow - Airport Management System

A comprehensive, full-stack airport management system built with **Node.js**, **Express**, **MongoDB**, and **jQuery/AJAX**. AeroFlow streamlines airport operations including flight management, passenger check-in, boarding processes, and real-time flight tracking.

![AeroFlow Banner](./screenshots/banner.png)

---

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [User Roles](#-user-roles)
  - [Admin](#1-admin)
  - [Staff](#2-staff)
  - [Passenger](#3-passenger)
- [System Architecture](#-system-architecture)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [API Documentation](#-api-documentation)
- [Screenshots](#-screenshots)
- [Project Structure](#-project-structure)
- [Database Schema](#-database-schema)
- [Future Enhancements](#-future-enhancements)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🚀 Features

### Core Functionality
- ✅ **Flight Management** - Create, update, and track flights in real-time
- ✅ **Passenger Check-in** - Streamlined check-in process with seat assignment
- ✅ **Boarding Queue Management** - Organized boarding with priority groups
- ✅ **Real-time Updates** - Socket.io integration for live flight status
- ✅ **Role-based Access Control** - Secure authentication with JWT tokens
- ✅ **Booking System** - Complete flight booking with passenger details
- ✅ **QR Code Boarding Pass** - Digital boarding passes with QR codes
- ✅ **Flight Status Board** - Airport-style departure/arrival displays
- ✅ **Analytics Dashboard** - Real-time statistics and insights

### Technical Features
- 🔐 **JWT Authentication** - Secure token-based authentication
- 📡 **WebSocket Support** - Real-time bidirectional communication
- 📊 **RESTful API** - Well-structured API endpoints
- 🎨 **Responsive Design** - Mobile-friendly Bootstrap 5 interface
- ⚡ **AJAX/jQuery** - Smooth, no-reload user experience
- 🗄️ **MongoDB Database** - Flexible NoSQL data storage
- 📧 **Email Notifications** - Automated booking confirmations

---

## 🛠️ Tech Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web application framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **Socket.io** - Real-time communication
- **JWT** - Authentication tokens
- **Bcrypt** - Password hashing
- **Nodemailer** - Email service

### Frontend
- **HTML5/CSS3** - Structure and styling
- **Bootstrap 5** - Responsive UI framework
- **jQuery** - DOM manipulation and AJAX
- **Font Awesome** - Icons
- **QRCode.js** - QR code generation

---

## 👥 User Roles

AeroFlow supports three distinct user roles, each with specific permissions and capabilities:

### 1. Admin 👨‍💼

**Access Level:** Full system access

**Capabilities:**

#### Flight Management
- ✈️ Create new flights with complete details (flight number, origin, destination, times, gates)
- ✏️ Edit existing flights and update flight information
- 🗑️ Delete flights from the system
- 🔄 Update flight status (Scheduled, Boarding, Departed, Delayed, Cancelled)
- 🚪 Assign and manage gates for flights
- 📊 View flight statistics and capacity information

#### Dashboard & Analytics
- 📈 View comprehensive system statistics
  - Total flights, bookings, passengers
  - Check-in and boarding rates
  - Flight status distribution
- 📊 Real-time metrics and KPIs
- 🎯 System performance monitoring
- 📅 Date-range analytics

#### Booking Management
- 👀 View all bookings across all flights
- 🔍 Search bookings by reference or passenger
- ✅ Check-in passengers manually
- 🎫 Manage seat assignments
- ❌ Cancel bookings if needed

#### Passenger Management
- 👥 View all registered passengers
- 📝 Create and edit passenger profiles
- 🔍 Search passengers by name, passport, or email
- 📋 View passenger booking history

#### Boarding Control
- 📋 Access boarding queues for all flights
- 📢 Call passengers for boarding
- ✈️ Mark passengers as boarding/boarded
- 📊 View boarding statistics per flight
- 🚫 Remove passengers from queue if needed

#### System Administration
- 👮 Manage user accounts and roles
- ⚙️ Configure system settings
- 🔐 Access control management
- 📧 Email notification settings

**Admin Dashboard Screenshot:**

![Admin Dashboard](/public/ScreenShots/admin-dashboard.png)

**Flight Management Interface:**

![Admin Flight Management](/public/ScreenShots/admin-flights.png)

**Admin Analytics:**

![Admin Analytics](/public/ScreenShots/admin-analytics.png)

---

### 2. Staff 👨‍✈️

**Access Level:** Operational access for airport staff

**Capabilities:**

#### Check-in Operations
- 🔍 Search passengers by:
  - Booking reference number
  - Passport number
- ✅ Check-in passengers
  - Verify passenger identity
  - Confirm booking details
  - Assign seats if not pre-assigned
  - Add baggage information
- 📊 View check-in statistics
  - Total bookings for the day
  - Checked-in passengers
  - Pending check-ins
  - Boarded passengers

#### Boarding Queue Management
- ➕ Add checked-in passengers to boarding queue
- 🎫 View boarding queue by flight
- 📢 Call passengers for boarding
- ✈️ Process boarding:
  - Mark as "Called"
  - Mark as "Boarding"
  - Mark as "Boarded"
- 📊 Monitor boarding progress:
  - Passengers waiting
  - Passengers called
  - Passengers boarding
  - Passengers boarded

#### Flight Information
- 👀 View flight schedules
- 📍 Check gate assignments
- ⏰ Monitor departure times
- 📋 Access passenger manifests

#### Real-time Updates
- 🔔 Receive live flight status changes
- 📡 Get boarding queue updates
- ⚡ Instant check-in confirmations

**Staff Check-in Interface:**

![Staff Check-in](/public/ScreenShots/staff-checkin.png)

**Booking Search Results:**

![Staff Search Results](/public/ScreenShots/staff-search.png)

**Boarding Queue Management:**

![Staff Boarding Queue](/public/ScreenShots/staff-boarding.png)

---

### 3. Passenger 🧳

**Access Level:** Self-service passenger portal

**Capabilities:**

#### Flight Booking
- 🔍 Search available flights
  - Filter by origin and destination
  - Select travel dates
  - Compare flight options
- ✈️ Book flights:
  - Enter passenger details
  - Select seat preference
  - Choose class (Economy, Business, First)
  - Add baggage
- 💳 Complete booking process
- 📧 Receive booking confirmation email

#### Manage Bookings
- 📋 View all personal bookings
- 🎫 Access booking details:
  - Flight information
  - Passenger details
  - Seat assignment
  - Booking status
- ✏️ Modify bookings 
- ❌ Cancel bookings

#### Digital Boarding Pass
- 📱 Download boarding pass with QR code
- 🖨️ Print boarding pass
- 📧 Receive boarding pass via email
- ✅ View check-in status

#### Flight Information
- 📺 View real-time flight status board
  - Departures and arrivals
  - Gate information
  - Flight delays
  - Boarding status
- 🔔 Receive booking notifications
- ⏰ Get boarding time alerts

#### Profile Management
- 👤 Create and manage passenger profile
- 📝 Save personal information:
  - Name and contact details
  - Passport information
  - Date of birth
  - Nationality
- 🔐 Secure account access
- 📧 Update email preferences

**Passenger Flight Search:**

![Passenger Flight Search](/public/ScreenShots/passenger-search.png)

**Booking Interface:**

![Passenger Booking](/public/ScreenShots/passenger-booking.png)

**My Bookings Dashboard:**

![Passenger Bookings](/public/ScreenShots/passenger-mybookings.png)

**Boarding Pass with QR Code:**

![Boarding Pass](/public/ScreenShots/passenger-boardingpass.png)

**Flight Status Board:**

![Flight Board](/public/ScreenShots/flight-board.png)

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │   Admin     │  │    Staff    │  │  Passenger  │         │
│  │  Interface  │  │  Interface  │  │  Interface  │         │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘         │
└─────────┼─────────────────┼─────────────────┼───────────────┘
          │                 │                 │
          └─────────────────┴─────────────────┘
                            │
          ┌─────────────────┴─────────────────┐
          │         AJAX/REST API             │
          │       (jQuery + Socket.io)        │
          └─────────────────┬─────────────────┘
                            │
┌─────────────────────────────────────────────────────────────┐
│                     APPLICATION LAYER                        │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Express.js Server                       │   │
│  │  ┌────────────┐  ┌──────────┐  ┌─────────────┐     │   │
│  │  │   Routes   │  │Controllers│  │  Middleware │     │   │
│  │  └────────────┘  └──────────┘  └─────────────┘     │   │
│  │  ┌────────────┐  ┌──────────┐  ┌─────────────┐     │   │
│  │  │ Auth (JWT) │  │ Validation│  │   Socket.io │     │   │
│  │  └────────────┘  └──────────┘  └─────────────┘     │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────────┐
│                      DATA LAYER                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                  MongoDB Database                    │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐          │   │
│  │  │  Users   │  │  Flights │  │Passengers│          │   │
│  │  └──────────┘  └──────────┘  └──────────┘          │   │
│  │  ┌──────────┐  ┌──────────────────────┐            │   │
│  │  │ Bookings │  │  Boarding Queues     │            │   │
│  │  └──────────┘  └──────────────────────┘            │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## 📥 Installation

### Prerequisites

- **Node.js** (v14 or higher)
- **MongoDB** (v4.4 or higher)
- **npm** or **yarn**
- **Git**

### Step 1: Clone the Repository

```bash
git clone https://github.com/kashubhatkar/AeroFlow.git
cd AeroFlow
```

### Step 2: Install Dependencies

```bash
npm install
```

### Step 3: Set Up Environment Variables

Create a `.env` file in the root directory:

```env
# Server Configuration
PORT=5000
NODE_ENV=development

# MongoDB Connection
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/aeroflow?retryWrites=true&w=majority

# JWT Secret
JWT_SECRET=your_super_secret_jwt_key_here_make_it_long_and_random
JWT_EXPIRE=30d

# Email Configuration (Nodemailer)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your-email@gmail.com
EMAIL_PASSWORD=your-app-specific-password
EMAIL_FROM=AeroFlow <noreply@aeroflow.com>

# Application URL
APP_URL=http://localhost:5000
```

### Step 4: Set Up MongoDB

#### Option A: MongoDB Atlas (Cloud)

1. Create account at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a new cluster
3. Create a database user
4. Whitelist your IP address
5. Get connection string and add to `.env`

#### Option B: Local MongoDB

```bash
# Install MongoDB locally
# macOS
brew install mongodb-community

# Ubuntu
sudo apt-get install mongodb

# Start MongoDB
mongod --dbpath /path/to/data/directory
```

### Step 5: Run the Application

#### Development Mode (with auto-reload)

```bash
npm run dev
```

#### Production Mode

```bash
npm start
```

The server will start on `http://localhost:5000`

### Step 6: Access the Application

Open your browser and navigate to:
- **Home Page:** `http://localhost:5000`
- **Admin Login:** `http://localhost:5000/pages/auth/login.html`

---

## ⚙️ Configuration

### Default Admin Account

After first setup, you can create an admin account via registration and manually update the role in MongoDB:

```javascript
// Using MongoDB Shell or Compass
db.users.updateOne(
  { email: "admin@aeroflow.com" },
  { $set: { role: "admin" } }
)
```

Or use the seed script (if provided):

```bash
npm run seed
```

### Email Configuration

For Gmail, you need to:
1. Enable 2-Factor Authentication
2. Generate an App Password
3. Use the App Password in `.env` file

### Socket.io Configuration

Socket.io is configured to run on the same port as the Express server. No additional configuration needed.

---

## 📡 API Documentation

### Authentication Endpoints

#### Register User
```http
POST /api/auth/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "role": "passenger"
}
```

#### Login
```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}
```

### Flight Endpoints

#### Get All Flights
```http
GET /api/flights?status=scheduled&limit=10&page=1
Authorization: Bearer {token}
```

#### Create Flight (Admin only)
```http
POST /api/flights
Authorization: Bearer {token}
Content-Type: application/json

{
  "flightNumber": "AA123",
  "airline": "AeroLine",
  "origin": "DUB",
  "destination": "BOM",
  "departureTime": "2025-12-15T10:00:00Z",
  "arrivalTime": "2025-12-15T22:00:00Z",
  "gate": "A1",
  "status": "scheduled",
  "capacity": {
    "economy": 150,
    "business": 30,
    "first": 10
  },
  "price": {
    "economy": 500,
    "business": 1500,
    "first": 3000
  }
}
```

#### Update Flight Status
```http
PUT /api/flights/:id
Authorization: Bearer {token}
Content-Type: application/json

{
  "status": "boarding"
}
```

### Booking Endpoints

#### Create Booking
```http
POST /api/bookings
Authorization: Bearer {token}
Content-Type: application/json

{
  "flightId": "flight_id_here",
  "passengerId": "passenger_id_here",
  "seatNumber": "12A",
  "class": "economy",
  "baggage": [
    {
      "weight": 20,
      "type": "checked"
    }
  ]
}
```

#### Get Booking by Reference
```http
GET /api/bookings/reference/:reference
Authorization: Bearer {token}
```

#### Check-in Booking
```http
PUT /api/bookings/:id/checkin
Authorization: Bearer {token}
```

### Boarding Endpoints

#### Get Boarding Queue
```http
GET /api/boarding/flight/:flightId
Authorization: Bearer {token}
```

#### Add to Boarding Queue
```http
POST /api/boarding/queue
Authorization: Bearer {token}
Content-Type: application/json

{
  "bookingId": "booking_id_here",
  "boardingGroup": "group-1"
}
```

#### Call Passenger
```http
PUT /api/boarding/:id/call
Authorization: Bearer {token}
```

#### Mark Passenger Boarded
```http
PUT /api/boarding/:id/boarded
Authorization: Bearer {token}
```

### Complete API Documentation

For detailed API documentation, see [API.md](./docs/API.md)

---

## 📸 Screenshots

### Admin Interface

#### Dashboard
![Admin Dashboard](./screenshots/admin-dashboard.png)
*Real-time system statistics and KPIs*

#### Flight Management
![Flight Management](./screenshots/admin-flights.png)
*Complete CRUD operations for flights*

#### Gate Management
![Gate Management](./screenshots/admin-gates.png)
*Assign and manage gates*

---

### Staff Interface

#### Check-in System
![Check-in Interface](./screenshots/staff-checkin.png)
*Search and check-in passengers*

#### Search Results
![Search Results](./screenshots/staff-search.png)
*Passenger booking details*

#### Boarding Queue
![Boarding Queue](./screenshots/staff-boarding.png)
*Manage passenger boarding process*

---

### Passenger Interface

#### Flight Search
![Flight Search](./screenshots/passenger-search.png)
*Search and compare flights*

#### Booking Process
![Booking Process](./screenshots/passenger-booking.png)
*Book flights with seat selection*

#### My Bookings
![My Bookings](./screenshots/passenger-mybookings.png)
*View and manage bookings*

#### Boarding Pass
![Boarding Pass](./screenshots/passenger-boardingpass.png)
*Digital boarding pass with QR code*

---

### Public Displays

#### Flight Status Board
![Flight Board](./screenshots/flight-board.png)
*Airport-style departure/arrival board*

---

## 📁 Project Structure

```
AeroFlow/
│
├── server/
│   ├── config/
│   │   └── db.js                   # MongoDB connection
│   │
│   ├── models/
│   │   ├── User.js                 # User schema
│   │   ├── Flight.js               # Flight schema
│   │   ├── Passenger.js            # Passenger schema
│   │   ├── Booking.js              # Booking schema
│   │   └── BoardingQueue.js        # Boarding queue schema
│   │
│   ├── controllers/
│   │   ├── authController.js       # Authentication logic
│   │   ├── flightController.js     # Flight CRUD operations
│   │   ├── passengerController.js  # Passenger management
│   │   ├── bookingController.js    # Booking operations
│   │   └── boardingController.js   # Boarding queue logic
│   │
│   ├── routes/
│   │   ├── auth.js                 # Auth routes
│   │   ├── flights.js              # Flight routes
│   │   ├── passengers.js           # Passenger routes
│   │   ├── bookings.js             # Booking routes
│   │   └── boarding.js             # Boarding routes
│   │
│   ├── middleware/
│   │   ├── auth.js                 # JWT verification
│   │   └── errorHandler.js         # Error handling
│   │
│   ├── services/
│   │   └── emailService.js         # Email notifications
│   │
│   └── server.js                   # Express app entry point
│
├── public/
│   ├── pages/
│   │   ├── auth/
│   │   │   ├── login.html          # Login page
│   │   │   └── register.html       # Registration page
│   │   │
│   │   ├── admin/
│   │   │   ├── dashboard.html      # Admin dashboard
│   │   │   ├── flights.html        # Flight management
│   │   │   └── gates.html          # Gate management
│   │   │
│   │   ├── staff/
│   │   │   ├── checkin.html        # Check-in interface
│   │   │   └── boarding.html       # Boarding management
│   │   │
│   │   └── public/
│   │       ├── flight-search.html  # Flight search
│   │       ├── booking.html        # Booking interface
│   │       ├── my-bookings.html    # User bookings
│   │       ├── booking-confirmation.html
│   │       └── flight-board.html   # Public flight board
│   │
│   ├── js/
│   │   ├── config.js               # API configuration
│   │   ├── auth.js                 # Auth utilities
│   │   ├── flights.js              # Flight operations
│   │   ├── boarding.js             # Boarding logic
│   │   ├── socket-client.js        # Socket.io client
│   │   └── flight-board.js         # Flight board logic
│   │
│   ├── css/
│   │   └── styles.css              # Custom styles
│   │
│   └── index.html                  # Landing page
│
├── screenshots/                     # Application screenshots
├── docs/                           # Additional documentation
├── .env                            # Environment variables
├── .gitignore                      # Git ignore rules
├── package.json                    # Dependencies
└── README.md                       # This file
```

---

## 🗄️ Database Schema

### User Collection
```javascript
{
  _id: ObjectId,
  name: String,
  email: String,
  password: String (hashed),
  role: String (admin/staff/agent/passenger),
  phone: String,
  passportNumber: String,
  dateOfBirth: Date,
  nationality: String,
  isProfileComplete: Boolean,
  createdAt: Date,
  updatedAt: Date
}
```

### Flight Collection
```javascript
{
  _id: ObjectId,
  flightNumber: String (unique),
  airline: String,
  origin: String,
  destination: String,
  departureTime: Date,
  arrivalTime: Date,
  gate: String,
  status: String (scheduled/boarding/departed/delayed/cancelled),
  capacity: {
    economy: Number,
    business: Number,
    first: Number
  },
  price: {
    economy: Number,
    business: Number,
    first: Number
  },
  createdAt: Date,
  updatedAt: Date
}
```

### Passenger Collection
```javascript
{
  _id: ObjectId,
  name: String,
  email: String,
  phone: String,
  passportNumber: String (unique),
  dateOfBirth: Date,
  nationality: String,
  createdAt: Date,
  updatedAt: Date
}
```

### Booking Collection
```javascript
{
  _id: ObjectId,
  bookingReference: String (unique, 6 chars),
  flightId: ObjectId (ref: Flight),
  passengerId: ObjectId (ref: Passenger),
  seatNumber: String,
  class: String (economy/business/first),
  status: String (confirmed/checked-in/boarded/cancelled),
  baggage: [{
    weight: Number,
    type: String,
    tagNumber: String
  }],
  checkInTime: Date,
  boardingTime: Date,
  createdAt: Date,
  updatedAt: Date
}
```

### BoardingQueue Collection
```javascript
{
  _id: ObjectId,
  bookingId: ObjectId (ref: Booking),
  flightId: ObjectId (ref: Flight),
  passengerId: ObjectId (ref: Passenger),
  boardingGroup: String (priority/group-1/group-2/group-3/general),
  queuePosition: Number,
  status: String (waiting/called/boarding/boarded/missed),
  calledAt: Date,
  boardedAt: Date,
  createdAt: Date,
  updatedAt: Date
}
```

---

## 🔮 Future Enhancements

### Phase 1 (Short-term)
- [ ] SMS notifications for boarding
- [ ] Multi-language support
- [ ] Dark mode theme
- [ ] Mobile app (React Native)
- [ ] Advanced search filters
- [ ] Seat map visualization
- [ ] Baggage tracking system

### Phase 2 (Mid-term)
- [ ] Payment gateway integration
- [ ] Loyalty program
- [ ] Flight change/upgrade requests
- [ ] Special assistance requests
- [ ] Meal preferences
- [ ] Travel insurance integration
- [ ] Multi-city bookings

### Phase 3 (Long-term)
- [ ] AI-powered recommendations
- [ ] Predictive analytics for delays
- [ ] Automated check-in reminders
- [ ] Virtual assistant chatbot
- [ ] Integration with third-party services
- [ ] Advanced reporting and analytics
- [ ] Airport lounge booking

---

## 🤝 Contributing

We welcome contributions to AeroFlow! Here's how you can help:

### How to Contribute

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/AmazingFeature
   ```
3. **Commit your changes**
   ```bash
   git commit -m 'Add some AmazingFeature'
   ```
4. **Push to the branch**
   ```bash
   git push origin feature/AmazingFeature
   ```
5. **Open a Pull Request**

### Contribution Guidelines

- Follow existing code style and conventions
- Write clear, descriptive commit messages
- Add comments for complex logic
- Update documentation for new features
- Test thoroughly before submitting PR
- Keep PRs focused on a single feature/fix

### Areas for Contribution

- 🐛 Bug fixes
- ✨ New features
- 📝 Documentation improvements
- 🎨 UI/UX enhancements
- ⚡ Performance optimizations
- 🧪 Testing coverage
- 🌐 Internationalization

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2025 AeroFlow

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 👨‍💻 Authors

- **Kahkasha Bhatkar** - *Full Stack Developer* - [GitHub](https://github.com/kashubhatkar)

---

## 🙏 Acknowledgments

- Bootstrap team for the excellent UI framework
- MongoDB team for the powerful database
- Express.js community for the robust framework
- Socket.io team for real-time capabilities
- All contributors who helped improve this project

---

## 📞 Support

For support, email support@aeroflow.com or open an issue on GitHub.

---

## 🔗 Links

- **GitHub Repository:** https://github.com/kashubhatkar/AeroFlow.git
- **Issue Tracker:** https://github.com/Kashubhatkar/AeroFlow/issues

---

<div align="center">

**Made with ❤️ **

⭐ Star this repository if you found it helpful!

</div>