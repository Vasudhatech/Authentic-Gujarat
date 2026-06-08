
# Authentic Gujarat

## Overview

Authentic Gujarat is a cultural discovery and commerce platform designed to preserve, promote, and provide access to Gujarat’s authentic food, traditional clothing, handicrafts, and cultural destinations.

The platform allows users to explore Gujarat’s heritage, discover local creators, learn cultural stories, and purchase authentic products from verified sources.

The project aims to bridge the gap between traditional Gujarati culture and modern digital technology.

---

# Problem Statement

Many people outside Gujarat face difficulties in:

* Finding authentic Gujarati food.
* Accessing genuine traditional clothing.
* Discovering trusted local artisans.
* Learning about Gujarat’s cultural heritage.
* Verifying authenticity of products and experiences.

As a result, local creators often have limited visibility while users struggle to find trustworthy cultural experiences.

---

# Proposed Solution

Authentic Gujarat provides a centralized platform where users can:

* Discover authentic Gujarati products.
* Connect with local creators.
* Explore cultural destinations.
* Learn the stories behind traditions.
* Purchase products from trusted sources.

The platform combines cultural discovery and e-commerce into a single experience.

---

# Core Modules

## 1. Food Module

Features:

* Traditional Gujarati food catalog
* Ready-to-Cook Kits
* Verified Restaurant Recommendations
* Frozen Food Options
* Regional Food Discovery

Examples:

* Dhokla
* Khandvi
* Thepla
* Fafda
* Dabeli
* Undhiyu

---

## 2. Clothing Module

Features:

* Traditional Gujarati Clothing
* Creator Profiles
* Follow Creator
* Authentic Product Information

Examples:

* Patola Saree
* Bandhani Saree
* Chaniya Choli
* Kediyu

---

## 3. Handicraft Module

Features:

* Handmade Products
* Home Decor
* Local Artisan Products
* Creator Information

Examples:

* Kutchi Embroidery
* Wooden Crafts
* Clay Art
* Decorative Items

---

## 4. Places Module

Features:

* Cultural Place Discovery
* Historical Information
* Cultural Stories
* Travel Information

Examples:

* Rann of Kutch
* Somnath Temple
* Dwarka
* Gir National Park
* Statue of Unity

---

# Authentication Module

Features:

* User Registration
* Login
* OTP Verification
* Forgot Password
* Password Reset
* User Session Management

Flow:

```text
Register
↓
Send OTP
↓
Verify OTP
↓
Account Created
↓
Login
```

---

# Shopping Module

Features:

* Add to Cart
* Cart Management
* Checkout
* Order Success
* Order History

Flow:

```text
Product Detail
↓
Add To Cart
↓
Cart
↓
Checkout
↓
Order Success
```

---

# User Module

Features:

* User Dashboard
* User Profile
* Wishlist
* Saved Items
* Order History
* Followed Creators

---

# User Journey Flow

```text
Home Page
↓
Explore Categories
↓
Food / Clothing / Handicrafts / Places
↓
Detail Page
↓
Authentication Gateway
↓
Register / Login
↓
OTP Verification
↓
Cart
↓
Checkout
↓
Order Success
↓
Dashboard
```

---

# System Architecture

```text
Frontend
(HTML + CSS + JavaScript)
           ↓

Django Views
           ↓

Business Logic
           ↓

Django ORM
           ↓

PostgreSQL Database
```

---

# Technology Stack

## Frontend

* HTML5
* CSS3
* JavaScript
* Figma

## Backend

* Python
* Django

## Database

* PostgreSQL

## Authentication

* Django Authentication System
* OTP Verification

## Tools

* Git
* GitHub
* VS Code

---

# Database Design

Main Tables:

### User

Stores:

* Full Name
* Email
* Mobile Number
* Password

### User Profile

Stores:

* Profile Image
* Address
* City
* State
* User Preferences

### User Role

Stores:

* Role Name
* Role Description

### OTP Verification

Stores:

* OTP
* Verification Status
* Expiry Time

### Food

Stores food information.

### Clothing

Stores clothing information.

### Handicraft

Stores handicraft information.

### Place

Stores cultural place information.

### Creator

Stores creator information.

### Cart

Stores user cart items.

### Order

Stores purchase information.

---

# Project Folder Structure

```text
authentic_gujarat/
│
├── manage.py
│
├── authentic_gujarat/
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
│
├── users/
│   ├── models.py
│   ├── views.py
│   ├── forms.py
│   ├── urls.py
│   └── templates/
│
├── food/
│   ├── models.py
│   ├── views.py
│   └── templates/
│
├── clothing/
│   ├── models.py
│   ├── views.py
│   └── templates/
│
├── handicrafts/
│   ├── models.py
│   ├── views.py
│   └── templates/
│
├── places/
│   ├── models.py
│   ├── views.py
│   └── templates/
│
├── creators/
│   ├── models.py
│   ├── views.py
│   └── templates/
│
├── cart/
│   ├── models.py
│   ├── views.py
│   └── templates/
│
├── orders/
│   ├── models.py
│   ├── views.py
│   └── templates/
│
├── static/
│
├── media/
│
└── templates/
```

---

# Future Enhancements

### Creator Marketplace

Allow creators to manage products and inventory.

### Verified Restaurant Network

Partner with authentic Gujarati restaurants.

### AI Recommendation System

Recommend products based on user interests.

### AR Preview

Show handicrafts inside user's room before purchase.

### Mobile Application

Android and iOS application support.

### Multilingual Support

* English
* Hindi
* Gujarati

### Online Booking

Booking for cultural tours and experiences.

---

# Current Development Status

Phase 1 Development

Completed:

* Project Planning
* User Flow Design
* Figma UI Design
* Database Planning
* Authentication Design

In Progress:

* Backend Development
* Authentication Module
* Database Implementation

Upcoming:

* Shopping Module
* Creator Module
* Dashboard Module

---

# Author

**Authentic Gujarat**

Preserving Gujarat’s culture through technology. 🌿

---

