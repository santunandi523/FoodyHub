# Foodies (FoodyHub)

A full-stack food delivery application built with Spring Boot, React, and MongoDB. The project includes an interactive food ordering assistant and nutrition calculator to help users discover dishes, build meals within a budget, and inspect macro information before ordering.

[![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.0.6-6DB33F?style=flat&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Java 17](https://img.shields.io/badge/Java-17-ED8B00?style=flat&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![React 19](https://img.shields.io/badge/React-19.2-61DAFB?style=flat&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8.0-646CFF?style=flat&logo=vite&logoColor=white)](https://vitejs.dev/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas%20%2F%20Local-47A248?style=flat&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![AWS S3](https://img.shields.io/badge/AWS-S3_Storage-569A31?style=flat&logo=amazons3&logoColor=white)](https://aws.amazon.com/s3/)
[![Razorpay](https://img.shields.io/badge/Razorpay-Payment_Gateway-02042B?style=flat&logo=razorpay&logoColor=white)](https://razorpay.com/)

---

## Overview

Foodies is an end-to-end food ordering platform consisting of:
1. **Customer Web App (`foodies-client`)**: Browse dishes by category, view item details, add items to cart, review proposed meal plans from the assistant, and complete checkout with Razorpay.
2. **Backend API (`foodiesapi`)**: Spring Boot service handling authentication, menu management, cart state, order workflows, payment verification, and the ordering assistant service.
3. **Admin Dashboard (`adminpanel`)**: Web interface for restaurant staff to add new dishes, upload food photos to Amazon S3, update pricing, and update live order delivery status.

---

## Architecture

The project uses a standard multi-tier structure:

```mermaid
flowchart TD
    subgraph Frontend ["Frontends"]
        Client["Customer App (React + Vite)\nPort 5173"]
        Admin["Admin Dashboard (React + Vite)\nPort 5174"]
    end

    subgraph Backend ["Backend API (Spring Boot)\nPort 8080"]
        Auth["Auth & JWT Filter"]
        Food["Food Controller"]
        Cart["Cart Controller"]
        Order["Order & Razorpay Controller"]
        Assistant["Assistant & Nutrition Controllers"]
        
        subgraph Internal ["Assistant Services"]
            Tools["Tool Registry"]
            NLP["LLM / NLP Service"]
            Search["Food Search"]
            Meal["Meal Planning"]
            Prop["Proposed Order Service"]
            Nutri["Nutrition Service"]
        end
    end

    subgraph Storage ["Storage & External Services"]
        DB[("MongoDB")]
        S3["AWS S3 Bucket"]
        Razorpay["Razorpay API"]
        LLM["Gemini / OpenAI API"]
    end

    Client --> Auth
    Admin --> Auth
    Auth --> Food & Cart & Order & Assistant

    Assistant --> NLP --> Tools
    Tools --> Search & Meal & Prop & Nutri

    Food --> S3 & DB
    Cart --> DB
    Order --> DB & Razorpay
    Search & Prop & Nutri --> DB
    NLP -.-> LLM
```

---

## Core Features

### 1. Interactive Ordering Assistant
* **Natural language food search**: Search by dish name, category, spice preference (mild, medium, spicy), or budget (e.g. *"Spicy meal for two under ₹500"*).
* **Live menu grounding**: Dishes are queried directly from MongoDB—item details, prices, and availability always match what is on the menu.
* **Proposed order flow**: Users can ask the assistant to swap items (e.g. *"Replace second dish with paneer"*), tweak quantities, or clear their proposed selection.
* **Cart safety**: The assistant prepares a proposed selection. The user explicitly reviews and clicks *"Add Proposed Meal to Cart"* before going through standard checkout. No orders are placed automatically.
* **Offline fallback**: If no LLM API key is configured or network is limited, a deterministic NLP parser handles search, swaps, and budget matching using the same backend services.

### 2. Nutrition & Calorie Tracking
* **Macro breakdown**: Tracks calories, protein, carbs, fat, fiber, serving sizes, and allergens.
* **Server-side math**: Macro totals scale directly with quantity ordered and are calculated in backend Java code.
* **Missing data notice**: If a menu item lacks verified nutrition data, the interface indicates that info is unavailable rather than showing estimated zeros.
* **Nutrition queries**: Search for meals meeting specific targets (e.g. *"Meals under 600 calories with at least 30g protein"*).

### 3. Food Delivery & Checkout
* **Category browsing**: Filter by Biriyani, Pizza, Burger, Rolls, Salads, Cake, and Ice Cream.
* **User accounts & Cart**: Stateless JWT authentication with persistent user shopping carts.
* **Razorpay checkout**: Online payment flow with backend HMAC-SHA256 signature verification.
* **Order tracking**: View real-time order history and preparation status.

---

## Tech Stack

* **Frontend**: React 19, Vite, Bootstrap 5, Bootstrap Icons, Axios, React Router 7.
* **Backend**: Java 17, Spring Boot 4, Spring Security, Spring Data MongoDB, JJWT, Razorpay Java SDK, AWS SDK for Java (S3).
* **Database**: MongoDB (Local or Atlas).
* **Storage**: Amazon S3 for food item images.
* **AI Provider**: Google Gemini (gemini-1.5-flash) or OpenAI (gpt-4o-mini) via configurable properties.

---

## Project Structure

```
Foodies/
├── foodiesapi/                 # Spring Boot backend
│   └── foodiesapi/
│       ├── pom.xml
│       ├── .env.example
│       └── src/
│           ├── main/java/in/onlineresturant/foodiesapi/
│           │   ├── config/     # Security, CORS, Mongo, S3 configs
│           │   ├── controller/ # REST endpoints
│           │   ├── entity/     # MongoDB document models
│           │   ├── filters/    # JWT filter
│           │   ├── io/         # DTO request / response objects
│           │   ├── repository/ # MongoDB data repositories
│           │   ├── service/    # Business logic & assistant services
│           │   └── util/       # JWT utilities
│           └── test/java/      # Backend tests
│
├── foodies-client/             # React customer web application
│   ├── package.json
│   ├── vite.config.js
│   └── src/
│       ├── components/         # UI components & assistant widgets
│       ├── context/            # Global cart & auth context
│       ├── pages/              # App routes & checkout pages
│       └── Service/            # Backend API connectors
│
└── adminpanel/                 # React admin portal
    ├── package.json
    └── src/
        └── pages/              # Add food, list food, live orders
```

---

## Getting Started

### Prerequisites
* Java 17+ (JDK)
* Node.js 18+ and npm
* MongoDB running locally on port `27017` (or MongoDB Atlas connection string)

---

### 1. Backend Setup

```bash
cd foodiesapi/foodiesapi

# Optional: configure local environment properties
cp .env.example .env

# Run the Spring Boot application (Windows)
.\mvnw.cmd spring-boot:run

# Or on Linux / macOS
./mvnw spring-boot:run
```

The API will start on `http://localhost:8080`.

*Note: If no `GEMINI_API_KEY` or `OPENAI_API_KEY` is set, the application uses the built-in parser and all features work out-of-the-box.*

---

### 2. Customer Frontend Setup

```bash
cd foodies-client

# Install dependencies
npm install

# Start development server
npm run dev
```

Open `http://localhost:5173` in your browser.

---

### 3. Admin Panel Setup

```bash
cd adminpanel

# Install dependencies
npm install

# Start development server
npm run dev
```

Open `http://localhost:5174` in your browser.

---

## Running Tests

To run the backend test suite:

```bash
cd foodiesapi/foodiesapi
.\mvnw.cmd test
```

Tests verify:
* Nutrition calculations and serving multipliers (`NutritionServiceTest`)
* Proposed order item replacements, subtotals, and delivery fee calculation (`ProposedOrderServiceTest`)
* Multi-attribute food filtering and vegetarian/spice preference matching (`AiFeatureTest`)

---

## License

This project is licensed under the MIT License.
