# Budgetr Info
## Budgetr 🦦

A comprehensive personal and collaborative budget management application built with React and Vite. Budgetr helps individuals and groups track income, expenses, bills, and budget allocations with an intuitive calendar-based interface.

## 🌟 Features

### Core Budget Management

- **Monthly Calendar View**: Visual representation of bills, paychecks, and budget blocks
- **Bill Tracking**: Add, edit, and mark bills as paid with recurring bill support
- **Income Management**: Track paychecks and allocate them to budget blocks
- **Budget Blocks**: Organize your budget into categories with start dates and allocations
- **Leftover Allocation**: Distribute remaining funds into savings categories

### Collaborative Features

- **Budget Pods**: Share budgets with family members or roommates
- **Pod Invitations**: Invite others via email to join your budget pod
- **Comprehensive View**: See combined financial data from all pod members
- **Individual Privacy**: Each member maintains their own data while sharing the overview

### Smart Automation

- **Recurring Bills**: Automatically create bills for future months
- **Recurring Blocks**: Set up repeating budget categories
- **Duplicate Cleanup**: Intelligent duplicate detection and removal
- **Month Navigation**: Easily switch between months with persistent state

### User Experience

- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Real-time Updates**: Instant feedback on budget changes
- **Collapsible Sections**: Organize your view with expandable budget breakdowns
- **Persistent State**: Remembers your selected month and preferences

## 🚀 Live Demo

Visit the live application: [https://budgetr-sigma.vercel.app/](https://budgetr-sigma.vercel.app/)

## 🛠️ Technology Stack

- **Frontend**: React 19.1.0 with modern hooks and functional components
- **Routing**: React Router DOM for navigation
- **Build Tool**: Vite for fast development and optimized builds
- **Styling**: CSS modules with responsive design
- **Backend**: RESTful API (hosted separately)
- **Deployment**: Vercel for frontend hosting

## 📦 Installation

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd budgetr
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Start the development server**

   ```bash
   npm run dev
   ```

4. **Build for production**

   ```bash
   npm run build
   ```

5. **Preview production build**
   ```bash
   npm run preview
   ```

## 🔧 Configuration

The application connects to a backend API. The API base URL is configured in `src/utils/api.js`:

```javascript
   const API_BASE_URL = "your-backend-api-url";
```

## 📱 Usage

### Getting Started

1. **Register/Login**: Create an account or log in to access your budget
2. **Add Income**: Start by adding your paychecks and income sources
3. **Create Budget Blocks**: Set up categories for your spending (rent, groceries, etc.)
4. **Add Bills**: Input your recurring and one-time bills with due dates
5. **Allocate Funds**: Distribute your income across budget blocks
6. **Track Progress**: Use the calendar view to monitor your monthly budget

### Collaborative Budgeting

1. **Create a Pod**: Set up a budget pod for shared expenses
2. **Invite Members**: Send email invitations to family or roommates
3. **Shared Overview**: View combined financial data from all members
4. **Individual Control**: Each member manages their own bills and income

### Advanced Features

- **Recurring Items**: Set bills and budget blocks to automatically repeat monthly
- **Month Navigation**: Use arrow keys or date picker to switch between months
- **Budget Breakdown**: Expand the "Block Breakdown" section for detailed analysis
- **Leftover Management**: Allocate surplus funds to savings categories

## 🏗️ Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── modals/         # Modal dialogs for various actions
│   ├── Calendar.jsx    # Main calendar view component
│   ├── Header.jsx      # Navigation and user controls
│   ├── Metrics.jsx     # Budget analytics and breakdowns
│   └── ...
├── pages/              # Main application pages
│   ├── Home.jsx        # Landing page with auth
│   └── Budget.jsx      # Main budget management interface
├── utils/              # Utility functions and services
│   ├── api.js          # API communication layer
│   ├── auth.js         # Authentication management
│   └── budget.js       # Budget-specific API calls
├── hooks/              # Custom React hooks
└── assets/             # Static assets and images
```

## 🔐 Authentication & Security

- JWT-based authentication with secure token storage
- Protected routes requiring authentication
- Password reset functionality via email
- Secure API communication with authorization headers

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🐛 Bug Reports & Feature Requests

Please use the GitHub Issues tab to report bugs or request new features. When reporting bugs, please include:

- Steps to reproduce the issue
- Expected behavior
- Actual behavior
- Browser and device information

## 🙏 Acknowledgments

- Built with React and Vite for optimal performance
- Deployed on Vercel for reliable hosting
- Backend API provides secure data management
- Responsive design ensures accessibility across devices

## Budgetr Backend API

A robust Go-based REST API for budget management with JWT authentication, user isolation, collaborative pod system, and email integration for user invitations and password recovery.

## 🌐 Live Demo & Deployment

**🚀 Production API:** `https://your-api-domain.com` (Live deployment available)  
**📱 Frontend Demo:** `https://your-frontend-domain.com` (Full-stack integration)  
**📊 Health Check:** `https://your-api-domain.com/health` (System monitoring)

### Deployment Details

- **Backend:** Deployed on Render.com with automatic deployments from GitHub
- **Database:** Production PostgreSQL instance with connection pooling
- **Email Service:** SendGrid integration for transactional emails
- **Environment:** Production-ready configuration with proper security settings

## 🎯 Project Highlights

### 💼 **Enterprise-Grade Architecture**

- **Clean Architecture** - Separation of concerns with handlers, services, repositories
- **Dependency Injection** - Modular design for easy testing and maintenance
- **Configuration Management** - Environment-based config with validation
- **Error Handling** - Consistent error responses with proper HTTP status codes

### 🔧 **Modern Go Development**

- **Latest Go 1.24+** - Utilizing cutting-edge language features
- **Type Safety** - Compile-time validation with Bun ORM
- **Concurrency** - Goroutines for graceful shutdown and background tasks
- **Memory Management** - Efficient resource usage with connection pooling

### 🚀 **Production-Ready Features**

- **Scalable Design** - Built to handle growing user bases and data
- **Security First** - JWT authentication, bcrypt hashing, input validation
- **Monitoring** - Health checks, structured logging, performance metrics
- **Email Integration** - Professional transactional emails with SendGrid

### 📊 **Complex Business Logic**

- **Multi-Tenant System** - User isolation with collaborative pod features
- **Financial Data Management** - Comprehensive budget tracking with time-based filtering
- **Invitation System** - Smart user detection and email-based invitations
- **Data Aggregation** - Optimized queries for dashboard and reporting features

## 🆕 What's New

- **🏰 Pod Invitation System**: Invite users to collaborative budget pods via email
- **📧 SendGrid Email Integration**: Professional email templates for invitations and password resets
- **👥 User Management**: Check user existence and smart invitation flow
- **🔄 Enhanced Password Reset**: Beautiful email-based password recovery
- **🗄️ Database Updates**: New pod structure and invitation tracking tables
- **📊 Comprehensive Pod Data**: Single API call to get all member financial data for shared dashboards
- **🏗️ Repository Pattern**: Organized data access layer for complex queries

## 🚀 Features

- 🔐 **JWT Authentication** - Secure token-based authentication
- 👤 **User Registration & Login** - Complete user management system
- 💰 **Budget Management** - Full CRUD operations for all budget entities
- 📅 **Month/Year Tracking** - Distinguish recurring items across time periods
- 🏰 **Pod System** - Collaborative budget pods with invitation system
- 📊 **Comprehensive Pod Data** - Single API call for all member financial data
- 📧 **Email Integration** - SendGrid-powered email system with beautiful templates
- 🔄 **Password Reset** - Professional email-based password recovery
- 👥 **User Invitations** - Invite existing and new users to budget pods
- 🏗️ **Repository Pattern** - Organized data access layer for complex queries
- 🗄️ **PostgreSQL Database** - With Bun ORM for type-safe queries
- 🏥 **Health Check Endpoints** - Monitor application and database status
- 🔒 **User Data Isolation** - All data scoped to authenticated users
- 📝 **Structured Logging** - Comprehensive logging with logrus
- 🛡️ **Input Validation** - Comprehensive validation for all inputs
- 🔄 **Database Migrations** - Automatic migration system
- 🌐 **CORS Support** - Configured for cross-origin requests
- ⚡ **Graceful Shutdown** - Proper server shutdown handling

## ⚡ Performance & Scalability

### Database Optimizations

- **Connection Pooling** - Configured with 25 max connections, 5 idle connections
- **Connection Lifecycle** - 5-minute connection lifetime for optimal resource usage
- **Transaction Isolation** - READ COMMITTED level prevents stale data issues
- **Type-Safe Queries** - Bun ORM provides compile-time query validation
- **Optimized Joins** - Repository pattern enables efficient multi-table queries

### Server Performance

- **Configurable Timeouts** - 15s read/write, 60s idle timeouts prevent resource leaks
- **Graceful Shutdown** - 30-second shutdown timeout ensures clean termination
- **Request Logging** - Structured logging with performance metrics (duration, status)
- **Health Monitoring** - Database connectivity checks with 5-second timeout

### Security & Reliability

- **Password Security** - bcrypt hashing with proper salt rounds
- **JWT Security** - 24-hour token expiration with secure signing
- **Input Sanitization** - Comprehensive validation prevents injection attacks
- **CORS Configuration** - Production-ready origin whitelisting
- **Error Handling** - Consistent error responses with proper HTTP status codes

## 🛠️ Tech Stack

### Backend Technologies

- **Go 1.24+** - Modern, high-performance language with excellent concurrency
- **Chi Router** - Lightweight, idiomatic HTTP router for Go
- **Bun ORM** - Type-safe SQL builder and ORM with PostgreSQL support
- **JWT (golang-jwt/jwt/v5)** - Secure token-based authentication
- **Logrus** - Structured logging with configurable levels and formatting
- **bcrypt** - Industry-standard password hashing

### Database & Infrastructure

- **PostgreSQL** - Robust relational database with ACID compliance
- **Database Migrations** - Automated schema versioning and updates
- **Connection Pooling** - Optimized database connection management
- **Transaction Isolation** - READ COMMITTED level for data consistency

### External Services

- **SendGrid** - Professional email delivery service
- **Render.com** - Cloud deployment platform (production-ready)

### Development & DevOps

- **Environment Configuration** - Flexible config management with .env support
- **Graceful Shutdown** - Proper server lifecycle management
- **Health Checks** - Application and database monitoring endpoints
- **CORS** - Configurable cross-origin resource sharing
- **Request Logging** - Comprehensive HTTP request/response logging

## 🏗️ Architecture

```File Structure
├── config/          # Configuration management
├── db/             # Database connection and migrations
│   └── migrations/ # Database migration files
├── handlers/       # HTTP request handlers
├── middleware/     # HTTP middleware (auth, CORS, logging)
├── models/         # Data models with Bun ORM
├── repositories/   # Data access layer with comprehensive queries
├── routes/         # Route definitions
├── services/       # External services (email, etc.)
├── utils/          # Utility functions (validation, responses)
└── logger/         # Logging configuration
```

### 🏗️ Repository Pattern

The application uses a repository pattern for complex data operations:

- **Separation of Concerns**: Data access logic is separated from business logic
- **Reusability**: Common data operations can be reused across handlers
- **Testability**: Easier to mock and test data access operations
- **Complex Queries**: Optimized queries for fetching related data efficiently

**Example Usage:**

```go
// Get complete user data including all financial entities
repo := repositories.NewUserDataRepository()
userData, err := repo.GetCompleteUserData(userID)

// Get comprehensive data for all pod members
podData, err := repo.GetPodMembersData(podID)
```

## 🚀 Quick Start

### Prerequisites

- Go 1.24+
- PostgreSQL
- Make sure you have `jq` installed for the test script (optional)

### Setup

1. **Clone and install dependencies:**

   ```bash
   go mod tidy
   ```

2. **Set up environment variables:**

   ```bash
   # Create .env file with your configuration
   echo "DATABASE_URL=postgres://username:password@localhost:5432/budgetr" > .env
   echo "JWT_SECRET=your-super-secret-jwt-key-change-this-in-production" >> .env
   echo "PORT=8080" >> .env

   # Email service configuration (SendGrid)
   echo "SENDGRID_API_KEY=your-sendgrid-api-key-here" >> .env
   echo "FROM_EMAIL=noreply@yourdomain.com" >> .env
   echo "FROM_NAME=Budgetr Team" >> .env
   echo "FRONTEND_URL=http://localhost:3000" >> .env
   ```

   **📧 SendGrid Setup:**

   1. Sign up at [SendGrid.com](https://sendgrid.com)
   2. Go to Settings → API Keys
   3. Create new API key with "Mail Send" permissions
   4. Add the key to your `.env` file

3. **Run the application:**

   ```bash
   go run main.go
   ```

4. **Test the API:**

   ```bash
   ./test_auth.sh
   ```

## 📚 API Documentation

### Authentication Endpoints

#### Register User

```http
POST /auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123",
  "first_name": "John",
  "last_name": "Doe"
}
```

**Response:**

```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "user": {
      "id": 1,
      "email": "user@example.com",
      "first_name": "John",
      "last_name": "Doe",
      "created_at": "2024-01-01T00:00:00Z",
      "updated_at": "2024-01-01T00:00:00Z"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

#### Login

```http
POST /auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response:**

```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "user": {
      "id": 1,
      "email": "user@example.com",
      "first_name": "John",
      "last_name": "Doe",
      "created_at": "2024-01-01T00:00:00Z",
      "updated_at": "2024-01-01T00:00:00Z"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

#### Forgot Password

```http
POST /auth/forgot-password
Content-Type: application/json

{
  "email": "user@example.com"
}
```

**Response:**

```json
{
  "success": true,
  "message": "If that email exists, you'll receive a reset link"
}
```

#### Reset Password

```http
POST /auth/reset-password
Content-Type: application/json

{
  "token": "your-reset-token",
  "user_id": "1",
  "new_password": "new-password123"
}
```

**Response:**

```json
{
  "success": true,
  "message": "Password updated successfully"
}
```

**Email Features:**

- 📧 **Professional Email**: Forgot password sends beautiful HTML emails
- 🔒 **Security**: 1-hour token expiration with secure hashing
- 🛡️ **Privacy**: Prevents email enumeration attacks
- 🎨 **Templates**: Beautiful HTML and plain text versions
- 🔗 **Frontend Links**: Automatically generates reset links to your frontend

#### Check User Exists

```http
GET /users/check?email=user@example.com
```

**Response:**

```json
{
  "success": true,
  "message": "User existence check completed",
  "data": {
    "exists": true,
    "email": "user@example.com"
  }
}
```

**Use Case:** Check if a user exists before sending pod invitations or other workflows.

### User Profile (Protected)

#### Get Profile

```http
GET /profile
Authorization: Bearer <token>
```

#### Update Profile

```http
PUT /profile
Authorization: Bearer <token>
Content-Type: application/json

{
  "first_name": "Jane",
  "last_name": "Smith"
}
```

### Budget Management (Protected)

All budget endpoints require authentication. Include the JWT token in the Authorization header.

#### Paychecks

**Get All Paychecks:**

```http
GET /paychecks
Authorization: Bearer <token>
```

**Get Paychecks by Month/Year:**

```http
GET /paychecks/monthly?month=8&year=2024
Authorization: Bearer <token>
```

**Create Paycheck:**

```http
POST /paychecks
Authorization: Bearer <token>
Content-Type: application/json

{
  "amount": 5000.00,
  "pay_date": "2024-01-15",
  "month": 1,
  "year": 2024,
  "block_allocation": "{\"rent\": 2000, \"food\": 500, \"savings\": 2500}",
  "pod_id": 1,
  "block_id": 1
}
```

**Get Specific Paycheck:**

```http
GET /paychecks/{id}
Authorization: Bearer <token>
```

**Update Paycheck:**

```http
PUT /paychecks/{id}
Authorization: Bearer <token>
Content-Type: application/json

{
  "amount": 5500.00,
  "pay_date": "2024-01-15",
  "month": 1,
  "year": 2024,
  "block_allocation": "{\"rent\": 2200, \"food\": 600, \"savings\": 2700}",
  "pod_id": 1,
  "block_id": 1
}
```

**Delete Paycheck:**

```http
DELETE /paychecks/{id}
Authorization: Bearer <token>
```

#### Bills

**Get All Bills:**

```http
GET /bills
Authorization: Bearer <token>
```

**Get Bills by Month/Year:**

```http
GET /bills/monthly?month=8&year=2024
Authorization: Bearer <token>
```

**Create Bill:**

```http
POST /bills
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Rent Payment",
  "due_date": "2024-01-20",
  "amount": 1200.00,
  "month": 1,
  "year": 2024,
  "reoccurring": true,
  "pod_id": 1,
  "is_paid": false
}
```

**Get Specific Bill:**

```http
GET /bills/{id}
Authorization: Bearer <token>
```

**Update Bill:**

```http
PUT /bills/{id}
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Rent Payment",
  "due_date": "2024-01-20",
  "amount": 1200.00,
  "month": 1,
  "year": 2024,
  "reoccurring": true,
  "pod_id": 1,
  "is_paid": true
}
```

**Delete Bill:**

```http
DELETE /bills/{id}
Authorization: Bearer <token>
```

#### Categories

**Get All Categories:**

```http
GET /categories
Authorization: Bearer <token>
```

**Get Categories by Month/Year:**

```http
GET /categories/monthly?month=8&year=2024
Authorization: Bearer <token>
```

**Create Category:**

```http
POST /categories
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Groceries",
  "month": 1,
  "year": 2024,
  "pod_id": 1,
  "progress": 0.0,
  "goal": 500.00,
  "allocation_percentage": 25.0,  // Percentage of total budget (0-100)
  "allocated_amount": 125.00      // Actual amount allocated based on percentage
}
```

**Get Specific Category:**

```http
GET /categories/{id}
Authorization: Bearer <token>
```

**Update Category:**

```http
PUT /categories/{id}
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Groceries",
  "month": 1,
  "year": 2024,
  "pod_id": 1,
  "progress": 250.00,
  "goal": 500.00,
  "allocation_percentage": 30.0,  // Percentage of total budget (0-100)
  "allocated_amount": 150.00      // Actual amount allocated based on percentage
}
```

**Delete Category:**

```http
DELETE /categories/{id}
Authorization: Bearer <token>
```

#### Blocks

**Get All Blocks:**

```http
GET /blocks
Authorization: Bearer <token>
```

**Get Blocks by Month/Year:**

```http
GET /blocks/monthly?month=8&year=2024
Authorization: Bearer <token>
```

**Create Block:**

```http
POST /blocks
Authorization: Bearer <token>
Content-Type: application/json

{
  "start_date": "2024-01-01",
  "month": 1,
  "year": 2024,
  "pod_id": 1,
  "name": "January Budget",
  "reoccurring": false
}
```

**Get Specific Block:**

```http
GET /blocks/{id}
Authorization: Bearer <token>
```

**Update Block:**

```http
PUT /blocks/{id}
Authorization: Bearer <token>
Content-Type: application/json

{
  "start_date": "2024-01-01",
  "month": 1,
  "year": 2024,
  "pod_id": 1,
  "name": "January Budget Updated",
  "reoccurring": true
}
```

**Delete Block:**

```http
DELETE /blocks/{id}
Authorization: Bearer <token>
```

#### Pods

**Get All Pods:**

```http
GET /pods
Authorization: Bearer <token>
```

**Create Pod:**

```http
POST /pods
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Family Budget Pod",
  "description": "Managing our household expenses together"
}
```

**Response:**

```json
{
  "success": true,
  "message": "Pod created successfully",
  "data": {
    "id": 1,
    "name": "Family Budget Pod",
    "description": "Managing our household expenses together",
    "user_id": 1,
    "members": [],
    "is_active": true,
    "created_at": "2024-12-06T10:00:00Z",
    "updated_at": "2024-12-06T10:00:00Z"
  }
}
```

**Get Specific Pod:**

```http
GET /pods/{id}
Authorization: Bearer <token>
```

**Send Pod Invitation:**

```http
POST /pods/{id}/invite
Authorization: Bearer <token>
Content-Type: application/json

{
  "email": "friend@example.com",
  "message": "Hey! Want to budget together?"
}
```

**Response:**

```json
{
  "success": true,
  "message": "Pod invitation sent successfully",
  "data": {
    "id": 1,
    "pod_id": 123,
    "invitee_email": "friend@example.com",
    "status": "pending",
    "created_at": "2024-12-06T10:00:00Z",
    "expires_at": "2024-12-13T10:00:00Z"
  }
}
```

**Email Features:**

- 📧 **Smart Detection**: Different emails for existing vs new users
- 🎨 **Beautiful Templates**: Professional HTML emails with branding
- 🔒 **Secure Tokens**: 7-day expiration with unique invite tokens
- 🚫 **Duplicate Prevention**: Won't send multiple invites to same email
- 👥 **User-Friendly**: Clear instructions for both user types

**Update Pod:**

```http
PUT /pods/{id}
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Updated Pod Name",
  "description": "Updated description",
  "is_active": true
}
```

**Delete Pod:**

```http
DELETE /pods/{id}
Authorization: Bearer <token>
```

**Get Comprehensive Pod Member Data:**

```http
GET /pods/{id}/members-data
Authorization: Bearer <token>
```

**Response:**

```json
{
  "success": true,
  "message": "Pod member data retrieved successfully",
  "data": {
    "pod_info": {
      "id": 123,
      "name": "Family Budget",
      "description": "Our family's shared budget",
      "user_id": 1,
      "members": ["john@example.com", "jane@example.com"],
      "is_active": true,
      "created_at": "2024-01-01T00:00:00Z",
      "updated_at": "2024-01-01T00:00:00Z"
    },
    "members": [
      {
        "user": {
          "id": 1,
          "email": "john@example.com",
          "first_name": "John",
          "last_name": "Doe",
          "created_at": "2024-01-01T00:00:00Z",
          "updated_at": "2024-01-01T00:00:00Z"
        },
        "bills": [
          {
            "bill_id": 1,
            "name": "Rent",
            "due_date": "2024-01-15",
            "amount": 1200.00,
            "month": 1,
            "year": 2024,
            "reoccurring": true,
            "pod_id": null,
            "is_paid": false,
            "user_id": 1
          }
        ],
        "blocks": [
          {
            "id": 1,
            "start_date": "2024-01-01",
            "month": 1,
            "year": 2024,
            "pod_id": null,
            "name": "January Budget",
            "reoccurring": false,
            "user_id": 1
          }
        ],
        "paychecks": [
          {
            "id": 1,
            "amount": 5000.00,
            "pay_date": "2024-01-15",
            "month": 1,
            "year": 2024,
            "block_allocation": "{\"rent\": 1200, \"food\": 500}",
            "pod_id": null,
            "block_id": 1,
            "user_id": 1
          }
        ],
        "categories": [
          {
            "id": 1,
            "name": "Groceries",
            "month": 1,
            "year": 2024,
            "pod_id": null,
            "progress": 250.00,
            "goal": 500.00,
            "allocation_percentage": 25.0,
            "allocated_amount": 125.00,
            "user_id": 1
          }
        ]
      },
      {
        "user": {
          "id": 2,
          "email": "jane@example.com",
          "first_name": "Jane",
          "last_name": "Smith"
        },
        "bills": [...],
        "blocks": [...],
        "paychecks": [...],
        "categories": [...]
      }
    ]
  }
}
```

**Features:**

- 📊 **Complete Data**: Returns all financial data for every pod member
- 🎯 **Single Request**: Get everything needed for shared calendars and dashboards
- 🔒 **Access Control**: Only pod members can access the data
- ⚡ **Optimized**: Efficient database queries with minimal round trips
- 🏗️ **Structured**: Clean separation between user info and financial data

**Use Cases:**

- 📅 **Shared Calendar**: Populate collaborative budget calendars with all members' data
- 📊 **Dashboard View**: Show comprehensive financial overview for all pod members
- 🤝 **Collaborative Planning**: Enable informed financial decisions with full transparency
- 📱 **Mobile Apps**: Single API call for complete pod data synchronization

### Health Check

#### Get Health Status

```http
GET /health
```

**Response:**

```json
{
  "success": true,
  "message": "Health check completed",
  "data": {
    "status": "healthy",
    "database": "connected",
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

## 🔧 Environment Variables

Create a `.env` file with the following variables:

```env
# Server Configuration
PORT=8080

# Database Configuration
DATABASE_URL=postgres://username:password@localhost:5432/budgetr

# JWT Configuration
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production

# Email Service Configuration (SendGrid)
SENDGRID_API_KEY=your-sendgrid-api-key-here
FROM_EMAIL=noreply@yourdomain.com
FROM_NAME=Budgetr Team

# Frontend URL (for email links)
FRONTEND_URL=https://yourdomain.com

# Logging Configuration (optional)
LOG_LEVEL=info
```

### Email Service Setup

To enable email functionality (password reset, pod invitations):

1. **Sign up for SendGrid:**

   - Visit [SendGrid.com](https://sendgrid.com)
   - Create a free account (up to 100 emails/day)

2. **Get API Key:**

   - Go to Settings → API Keys
   - Create new API key with "Mail Send" permissions
   - Copy the API key

3. **Configure Environment:**

   - Set `SENDGRID_API_KEY` to your API key
   - Set `FROM_EMAIL` to a verified sender email
   - Set `FRONTEND_URL` to your frontend domain

4. **Domain Setup (Recommended):**
   - Verify your domain in SendGrid
   - Set up SPF/DKIM records for better deliverability

## 🗄️ Database Schema

The application automatically runs migrations on startup. Key tables include:

### Users Table

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### Budget Tables (All with user_id foreign key)

- `paycheck` - User paychecks with block allocation, optional block association, and month/year tracking
- `bills` - User bills with names, due dates, payment status, and month/year tracking
- `categories` - Budget categories with progress tracking and month/year tracking
- `blocks` - Budget blocks with start dates, reoccurring settings, and month/year tracking
- `pod` - Budget pods for collaborative budgeting
- `pod_invitations` - Pod invitation tracking with email integration
- `password_reset_tokens` - Secure password reset tokens

### Bills Table Schema

```sql
CREATE TABLE bills (
    bill_id BIGSERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    due_date VARCHAR(255) NOT NULL,
    amount DECIMAL NOT NULL,
    month INTEGER NOT NULL,  -- 1-12
    year INTEGER NOT NULL,   -- e.g., 2024
    reoccurring BOOLEAN,
    pod_id BIGINT,
    is_paid BOOLEAN,
    user_id BIGINT NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### Pod Table Schema

```sql
CREATE TABLE pod (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    user_id BIGINT NOT NULL,
    members TEXT[],  -- Array of member emails
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### Pod Invitations Table Schema

```sql
CREATE TABLE pod_invitations (
    id BIGSERIAL PRIMARY KEY,
    pod_id BIGINT NOT NULL,
    inviter_id BIGINT NOT NULL,
    invitee_email VARCHAR(255) NOT NULL,
    status VARCHAR(50) NOT NULL DEFAULT 'pending',
    token VARCHAR(255) NOT NULL UNIQUE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP WITH TIME ZONE NOT NULL,
    FOREIGN KEY (pod_id) REFERENCES pod(id) ON DELETE CASCADE,
    FOREIGN KEY (inviter_id) REFERENCES users(id) ON DELETE CASCADE,
    CHECK (status IN ('pending', 'accepted', 'expired', 'declined'))
);
```

### Password Reset Tokens Table Schema

```sql
CREATE TABLE password_reset_tokens (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL,
    token_hash VARCHAR(255) NOT NULL,
    expires_at TIMESTAMP WITH TIME ZONE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### Paycheck Table Schema

```sql
CREATE TABLE paycheck (
    id BIGSERIAL PRIMARY KEY,
    amount DECIMAL NOT NULL,
    pay_date VARCHAR(255) NOT NULL,
    month INTEGER NOT NULL,  -- 1-12
    year INTEGER NOT NULL,   -- e.g., 2024
    block_allocation JSONB,
    pod_id BIGINT,
    block_id BIGINT,
    user_id BIGINT NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### Block Table Schema

```sql
CREATE TABLE block (
    id BIGSERIAL PRIMARY KEY,
    start_date VARCHAR(255) NOT NULL,
    month INTEGER NOT NULL,  -- 1-12
    year INTEGER NOT NULL,   -- e.g., 2024
    pod_id BIGINT,
    name VARCHAR(255) NOT NULL,
    reoccurring BOOLEAN NOT NULL DEFAULT false,
    user_id BIGINT NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### Category Table Schema

```sql
CREATE TABLE catagory (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    month INTEGER NOT NULL,  -- 1-12
    year INTEGER NOT NULL,   -- e.g., 2024
    pod_id BIGINT,
    progress DECIMAL NOT NULL DEFAULT 0,
    goal DECIMAL NOT NULL DEFAULT 0,
    allocation_percentage DECIMAL NOT NULL DEFAULT 0,
    allocated_amount DECIMAL NOT NULL DEFAULT 0,
    user_id BIGINT NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    CONSTRAINT check_allocation_percentage CHECK (allocation_percentage >= 0 AND allocation_percentage <= 100)
);

-- The allocation_percentage field represents what percentage of the total budget
-- this category should receive (0-100%). The allocated_amount field stores the
-- actual monetary amount based on that percentage.
```

## 📅 Month/Year Tracking

The API now supports month/year tracking to distinguish recurring items across different time periods:

### Features

- **Recurring Item Support**: Same bill/paycheck can exist for different months
- **Monthly Filtering**: Get all items for a specific month/year
- **Validation**: Ensures month (1-12) and year (2000-2100) are valid
- **User Isolation**: Only returns data for the authenticated user

### Monthly Endpoints

All budget entities support monthly filtering:

- `GET /paychecks/monthly?month=8&year=2024`
- `GET /bills/monthly?month=8&year=2024`
- `GET /blocks/monthly?month=8&year=2024`
- `GET /categories/monthly?month=8&year=2024`

### Example Usage

```bash
# Get all bills for August 2024
curl "http://localhost:8080/bills/monthly?month=8&year=2024" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"

# Get all paychecks for January 2024
curl "http://localhost:8080/paychecks/monthly?month=1&year=2024" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

### Request Format

When creating or updating items, include the month and year:

```json
{
  "name": "Rent",
  "amount": 1200.0,
  "due_date": "2024-08-15",
  "month": 8,
  "year": 2024,
  "reoccurring": true
}
```

## 🔐 Security Features

- **Password Hashing**: Uses bcrypt for secure password storage
- **JWT Authentication**: Secure token-based authentication with 24-hour expiration
- **User Isolation**: All data is scoped to the authenticated user
- **Input Validation**: Comprehensive validation for all inputs
- **CORS Support**: Configured for cross-origin requests
- **SQL Injection Protection**: Using parameterized queries with Bun ORM

## 📊 Response Format

All endpoints return consistent JSON responses:

### Success Response

```json
{
  "success": true,
  "message": "Operation completed successfully",
  "data": { ... }
}
```

### Error Response

```json
{
  "success": false,
  "error": "Error message here"
}
```

## 🚨 Error Handling

Common HTTP status codes:

- `200` - Success
- `400` - Bad Request (validation errors)
- `401` - Unauthorized (invalid/missing token)
- `404` - Not Found
- `409` - Conflict (e.g., email already exists)
- `500` - Internal Server Error

## 🧪 Testing

### Manual Testing

```bash
# Test health endpoint
curl http://localhost:8080/health

# Register a user
curl -X POST http://localhost:8080/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email": "test@example.com", "password": "password123", "first_name": "John", "last_name": "Doe"}'

# Login
curl -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "test@example.com", "password": "password123"}'

# Use the token for protected endpoints
curl -X GET http://localhost:8080/paychecks \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"

# Test monthly filtering
curl -X GET "http://localhost:8080/bills/monthly?month=8&year=2024" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"

# Get comprehensive pod member data
curl -X GET "http://localhost:8080/pods/1/members-data" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

### Automated Testing

```bash
# Run the test script
./test_auth.sh

# Run Go tests
go test ./...
```

## 🏆 Code Quality & Best Practices

### 📋 **Development Standards**

- **Clean Code** - Consistent naming conventions and readable code structure
- **Error Handling** - Comprehensive error handling with proper logging
- **Input Validation** - Server-side validation for all user inputs
- **Security Practices** - Password hashing, JWT tokens, SQL injection prevention

### 🧪 **Testing Strategy**

- **Integration Tests** - Automated test script covering authentication flow
- **Manual Testing** - Comprehensive curl examples for all endpoints
- **Health Monitoring** - Built-in health checks for system monitoring
- **Error Testing** - Validation of error scenarios and edge cases

### 📝 **Documentation**

- **Comprehensive API Docs** - Detailed endpoint documentation with examples
- **Code Comments** - Well-documented code with clear explanations
- **Setup Instructions** - Step-by-step deployment and development guides
- **Architecture Diagrams** - Clear project structure and data flow

### 🔧 **Development Tools**

- **Environment Management** - Flexible configuration with .env support
- **Database Migrations** - Version-controlled schema changes
- **Logging System** - Structured logging with configurable levels
- **Development Scripts** - Automated testing and setup scripts

## 🔄 Database Migrations

Migrations are automatically run on startup. The system includes:

- **Automatic Migration Detection**: Scans `db/migrations/` directory
- **Safe Migration Execution**: Handles existing tables and constraints
- **Error Recovery**: Graceful handling of migration errors
- **Default User Creation**: Creates default user for existing data

## 🚀 Deployment

### Production Considerations

1. **Environment Variables**: Set proper production values
2. **Database**: Use production PostgreSQL instance
3. **JWT Secret**: Use strong, unique secret
4. **Email Service**: Configure SendGrid API key
5. **Domain Setup**: Configure proper FROM_EMAIL domain
6. **HTTPS**: Configure SSL/TLS
7. **Rate Limiting**: Consider adding rate limiting middleware
8. **Monitoring**: Add application monitoring
9. **Backup**: Set up database backups

### Environment Variables

| Variable           | Description                  | Required | Example                                 |
| ------------------ | ---------------------------- | -------- | --------------------------------------- |
| `DATABASE_URL`     | PostgreSQL connection string | ✅       | `postgres://user:pass@host:5432/dbname` |
| `JWT_SECRET`       | Secret key for JWT tokens    | ✅       | `your-super-secret-key`                 |
| `PORT`             | Server port                  | ✅       | `8080`                                  |
| `SENDGRID_API_KEY` | SendGrid API key for emails  | ✅       | `SG.abc123...`                          |
| `FROM_EMAIL`       | Sender email address         | ✅       | `noreply@yourdomain.com`                |
| `FROM_NAME`        | Sender display name          | ✅       | `Budgetr Team`                          |
| `FRONTEND_URL`     | Frontend URL for email links | ✅       | `https://yourdomain.com`                |

### Docker Deployment

```dockerfile
FROM golang:1.24-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN go build -o main .

FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/
COPY --from=builder /app/main .
EXPOSE 8080
CMD ["./main"]
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

## 📄 License

MIT License - see LICENSE file for details

## 🆘 Support

For issues and questions:

1. Check the documentation
2. Review the error logs
3. Test with the provided scripts
4. Open an issue on GitHub

---

Built with ❤️ using Go, PostgreSQL, and Bun ORM\*\*
