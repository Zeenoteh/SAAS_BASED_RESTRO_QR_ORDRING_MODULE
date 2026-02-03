# EatHub Restaurant Management System API Documentation

## Overview
This document provides comprehensive API documentation for the EatHub Restaurant Management System, a full-stack application built for restaurant operations management.

## Base URL
```
https://eathubbackend-1.onrender.com
```

## Authentication
The system uses JWT (JSON Web Tokens) for authentication. Login endpoints return tokens that should be included in the Authorization header for protected routes.

## API Endpoints

### Authentication Endpoints

#### 1. Super Admin Login
**Endpoint:** `POST /superAdminLogin`
**Purpose:** Authenticate super admin users
**Request Body:**
```json
{
  "email": "superadmineathub@gmail.com",
  "password": "superadmin@123"
}
```
**Response (200):**
```json
{
  "message": "Login successful",
  "userId": "super_admin_001",
  "token": "jwt_token_here",
  "user": {
    "name": "Super Admin",
    "email": "superadmineathub@gmail.com",
    "role": "super_admin"
  }
}
```

#### 2. Restaurant Admin Login
**Endpoint:** `POST /restaurantLogin`
**Request Body:**
```json
{
  "email": "admin@example.com",
  "password": "password123"
}
```

#### 3. Waiter Login
**Endpoint:** `POST /restaurant/waiterLogin`
**Request Body:**
```json
{
  "email": "waiter@example.com",
  "password": "password123"
}
```

#### 4. Kitchen Staff Login
**Endpoint:** `POST /restaurant/kotLogin`
**Request Body:**
```json
{
  "email": "chef@example.com",
  "password": "password123"
}
```

#### 5. Customer Login
**Endpoint:** `POST /loginCustomer`
**Request Body:**
```json
{
  "email": "customer@example.com",
  "password": "password123"
}
```

### Order Management

#### Create New Order
**Endpoint:** `POST /addNewOrder`
**Request Body:**
```json
{
  "id": "order_id",
  "table_id": "table_id",
  "restaurant_id": "restaurant_id",
  "status": "Pending",
  "total_price": "2000",
  "items": "[]"
}
```

#### Get Orders by Restaurant
**Endpoint:** `GET /getOrderRestaurant/:restaurant_id`

#### Get Orders for Kitchen
**Endpoint:** `GET /getOrdersKitchen/:restaurant_id`

#### Update Order Status
**Endpoint:** `PUT /updateOrderStatus/:order_id`
**Request Body:**
```json
{
  "status": "Preparing"
}
```

#### Get Orders by Waiter
**Endpoint:** `GET /getOrdersWaiter/:waiter_id`

#### Get Orders by Customer
**Endpoint:** `GET /getOrderCustomer/:customer_id`

#### Get Orders by Table
**Endpoint:** `GET /getOrdersByTable/:table_id`

#### Get Order Details
**Endpoint:** `GET /getOrderDetails/:order_id`

### Payment Management

#### Create Payment
**Endpoint:** `POST /createPayment`
**Request Body:**
```json
{
  "id": "payment_id",
  "order_id": "order_id",
  "restaurant_id": "restaurant_id",
  "amount": "2000",
  "payment_method": "cash",
  "status": "pending"
}
```

#### Update Order Payment Status
**Endpoint:** `PUT /updateOrderPaymentStatus/:order_id`
**Request Body:**
```json
{
  "payment_status": "paid"
}
```

#### Get Payment Settings
**Endpoint:** `GET /getPaymentSettings/:restaurant_id`

#### Update Payment Settings
**Endpoint:** `PUT /updatePaymentSettings/:restaurant_id`

#### Get Payments by Restaurant
**Endpoint:** `GET /getPayments/:restaurant_id`

### Display Settings

#### Get Display Settings
**Endpoint:** `GET /getDisplaySettings/:restaurant_id`

#### Update Display Settings
**Endpoint:** `PUT /updateDisplaySettings/:restaurant_id`

### Restaurant Management

#### Create Restaurant
**Endpoint:** `POST /restaurant`
**Request Body:**
```json
{
  "id": "restaurant_id",
  "name": "Restaurant Admin Name",
  "email": "admin@restaurant.com",
  "password": "password123",
  "restaurentname": "Restaurant Name",
  "branchname": "Branch Name",
  "branchaddress": "Branch Address",
  "phonenumber": "+1234567890",
  "country": "Country",
  "countrycode": "+1"
}
```

#### Get Restaurant by ID
**Endpoint:** `GET /restaurant/:id`

#### Get All Restaurants
**Endpoint:** `GET /restaurant`

### Staff Management

#### Get Staff by Restaurant
**Endpoint:** `GET /restaurant_details/getStaff/:restaurant_id`

#### Add Staff Member
**Endpoint:** `POST /restaurant_details/addStaff`
**Request Body:**
```json
{
  "staff_id": "staff_id",
  "staff_name": "Staff Name",
  "restaurant_id": "restaurant_id",
  "staff_email": "staff@example.com",
  "staff_phone": "+1234567890",
  "staff_role": "waiter",
  "password": "password123"
}
```

#### Update Staff Member
**Endpoint:** `PUT /restaurant_details/updateStaff`

#### Delete Staff Member
**Endpoint:** `DELETE /restaurant_details/deleteStaff/:staff_id/:restaurant_id`

#### Add Staff Role
**Endpoint:** `POST /restaurant_details/addRole`

### Area and Table Management

#### Add Areas
**Endpoint:** `POST /restaurant_details/addAreas`
**Request Body:**
```json
[
  {
    "area_id": "area_id",
    "area_name": "Main Dining",
    "restaurant_id": "restaurant_id"
  }
]
```

#### Update Area
**Endpoint:** `PUT /restaurant_details/updateArea`

#### Delete Area
**Endpoint:** `DELETE /deleteArea/:area_id/:restaurant_id`

#### Get Areas by Restaurant
**Endpoint:** `GET /getAreas/:restaurant_id`

#### Add Tables
**Endpoint:** `POST /restaurant_details/addTable`
**Request Body:**
```json
[
  {
    "table_id": "table_id",
    "table_name": "Table 1",
    "table_capacity": "4",
    "table_status": "active",
    "restaurant_id": "restaurant_id",
    "area_id": "area_id"
  }
]
```

#### Update Table
**Endpoint:** `PUT /restaurant_details/updateTable/`

#### Delete Table
**Endpoint:** `DELETE /deleteTable/:table_id/:restaurant_id`

#### Get Tables by Area
**Endpoint:** `GET /getTables/:area_id`

#### Get Table Name
**Endpoint:** `GET /getTableName/:table_id`

### Menu Management

#### Add Menu Categories
**Endpoint:** `POST /restaurant_details/addMenuCategory`
**Request Body:**
```json
[
  {
    "menu_category_id": "category_id",
    "menu_category_name": "Appetizers",
    "restaurant_id": "restaurant_id"
  }
]
```

#### Update Menu Category Name
**Endpoint:** `PUT /restaurant_details/updateMenuCategoryName`

#### Delete Menu Category
**Endpoint:** `DELETE /deleteMenuCategoryCompletly/:category_id`

#### Get Menu Categories
**Endpoint:** `GET /restaurant_details/getMenuCategory/:restaurant_id`

#### Add Menu Items
**Endpoint:** `POST /restaurant_details/addMenuItems`
**Request Body:**
```json
[
  {
    "item_id": "item_id",
    "item_name": "Caesar Salad",
    "item_dec": "Fresh romaine lettuce",
    "category_name": "Appetizers",
    "item_price": "250",
    "item_menu_category_id": "category_id",
    "item_category": "Vegetarian",
    "item_availabiliy": "available",
    "item_preparation_time": "10",
    "restaurant_id": "restaurant_id"
  }
]
```

#### Get Menu Items
**Endpoint:** `GET /getMenuItems/:restaurant_id`

#### Update Menu Item
**Endpoint:** `PUT /restaurant_details/updateMenuItem`

#### Delete Menu Item
**Endpoint:** `DELETE /deleteMenuItem/:item_id/:restaurant_id`

### Waiter Request Management

#### Create Waiter Request
**Endpoint:** `POST /createWaiterRequest`
**Request Body:**
```json
{
  "id": "request_id",
  "restaurant_id": "restaurant_id",
  "table_id": "table_id",
  "table_name": "Table 1",
  "customer_id": "customer_id",
  "customer_name": "Customer Name",
  "request_type": "water",
  "notes": "Need water refill"
}
```

#### Get Pending Waiter Requests
**Endpoint:** `GET /getPendingWaiterRequests/:restaurant_id`

#### Get Waiters with Status
**Endpoint:** `GET /getWaitersWithStatus/:restaurant_id`

#### Assign Waiter to Request
**Endpoint:** `PUT /assignWaiterToRequest/:request_id`
**Request Body:**
```json
{
  "waiter_id": "waiter_id"
}
```

#### Update Waiter Status
**Endpoint:** `PUT /updateWaiterStatus/:waiter_id`
**Request Body:**
```json
{
  "status": "busy"
}
```

#### Complete Waiter Request
**Endpoint:** `PUT /completeWaiterRequest/:request_id`

#### Get Waiter Details
**Endpoint:** `GET /waiterDetailsRestaurant/:waiter_id`

### Admin-Waiter Communication

#### Create Admin Call
**Endpoint:** `POST /createAdminCall`
**Request Body:**
```json
{
  "id": "call_id",
  "restaurant_id": "restaurant_id",
  "waiter_id": "waiter_id",
  "waiter_name": "Waiter Name",
  "admin_id": "admin_id",
  "admin_name": "Admin Name",
  "message": "Please check table 5"
}
```

#### Get Pending Admin Calls for Waiter
**Endpoint:** `GET /getPendingAdminCallsWaiter/:waiter_id`

#### Get Admin Calls for Restaurant
**Endpoint:** `GET /getAdminCallsRestaurant/:restaurant_id`

#### Update Admin Call Status
**Endpoint:** `PUT /updateAdminCallStatus/:id`
**Request Body:**
```json
{
  "status": "answered"
}
```

### Restaurant Chat

#### Get Restaurant Messages
**Endpoint:** `GET /restaurant_messages/:restaurant_id`

#### Post Restaurant Message
**Endpoint:** `POST /restaurant_messages`
**Request Body:**
```json
{
  "id": "message_id",
  "restaurant_id": "restaurant_id",
  "sender_id": "sender_id",
  "sender_role": "admin",
  "sender_name": "Admin Name",
  "message": "Hello team"
}
```

### Reservation Management

#### Get Reservations by Restaurant
**Endpoint:** `GET /getReservations/:restaurant_id`

#### Add Reservation
**Endpoint:** `POST /addReservation`
**Request Body:**
```json
{
  "id": "reservation_id",
  "restaurant_id": "restaurant_id",
  "customer_name": "Customer Name",
  "email": "customer@example.com",
  "phone": "+1234567890",
  "date": "2023-01-15",
  "time": "19:00",
  "guests": 4,
  "table_id": "table_id",
  "notes": "Birthday celebration",
  "status": "pending"
}
```

#### Update Reservation
**Endpoint:** `PUT /updateReservation/:id`

#### Delete Reservation
**Endpoint:** `DELETE /deleteReservation/:id`

### Super Admin Endpoints

#### Initialize Super Admin
**Endpoint:** `POST /superAdmin/initialize`

#### Super Admin Logout
**Endpoint:** `POST /superAdmin/logout`

#### Get All Restaurants (Super Admin)
**Endpoint:** `GET /superAdmin/getAllRestaurants`
**Headers:** `Authorization: Bearer <jwt_token>`

#### Update Restaurant Status (Super Admin)
**Endpoint:** `PUT /superAdmin/updateRestaurantStatus/:restaurant_id`
**Headers:** `Authorization: Bearer <jwt_token>`
**Request Body:**
```json
{
  "is_active": true,
  "is_suspended": false
}
```

#### Delete Restaurant (Super Admin)
**Endpoint:** `DELETE /superAdmin/deleteRestaurant/:restaurant_id`
**Headers:** `Authorization: Bearer <jwt_token>`

#### Get Restaurant Stats (Super Admin)
**Endpoint:** `GET /superAdmin/getRestaurantStats/:restaurant_id`
**Headers:** `Authorization: Bearer <jwt_token>`

### Utility Endpoints

#### Health Check
**Endpoint:** `GET /ping`
**Response:** `"pong"`

## Error Responses
All endpoints may return the following error responses:
- `400 Bad Request`: Invalid request data
- `401 Unauthorized`: Authentication required
- `403 Forbidden`: Insufficient permissions
- `404 Not Found`: Resource not found
- `500 Internal Server Error`: Server error

## Data Types
- All IDs are strings (UUID format)
- Prices are stored as strings representing amounts
- Dates are in ISO format
- Phone numbers include country codes
- Status fields use predefined values (pending, active, completed, etc.)

## Rate Limiting
No rate limiting is currently implemented.

## CORS Configuration
The API allows requests from:
- `http://localhost:3000`
- `https://ptabletrack.vercel.app`
- `https://eathubfrontone.vercel.app`

## Database
- PostgreSQL database
- Connection pooling enabled
- SSL required for production

## Security Notes
- Passwords are hashed using bcrypt
- JWT tokens expire in 30 days
- HttpOnly cookies used for super admin sessions
- CORS configured for specific origins

---
*Generated on January 22, 2026*
*EatHub Restaurant Management System - College/Internship Project*</content>
<parameter name="filePath">c:\Users\k\ttmain\backend\API_DOCUMENTATION.md