# System Architecture & Technical Specifications

This document describes the technical architecture, data flows, and subsystem interactions of the Foodies platform.

---

## 1. System Overview

Foodies is structured as a decoupled multi-tier web application:
* **Frontend Tier**: Two single-page applications built with React and Vite:
  * Customer web app (`foodies-client`) running on port `5173`.
  * Restaurant administrative portal (`adminpanel`) running on port `5174`.
* **Backend Tier**: A Spring Boot application (`foodiesapi`) running on port `8080`, providing RESTful APIs for catalog browsing, user authentication, cart management, Razorpay payment verification, and the ordering assistant.
* **Data & Storage Tier**: 
  * MongoDB for document persistence (foods, carts, orders, users, proposed orders, conversation logs).
  * AWS S3 bucket for storing uploaded dish images.
  * Razorpay payment gateway for transaction verification.

---

## 2. High-Level Component Layout

```mermaid
graph TB
    subgraph Clients ["Client Applications"]
        Customer["Customer Web App (React)\nPort 5173"]
        Admin["Admin Portal (React)\nPort 5174"]
    end

    subgraph SecurityLayer ["Security & Routing"]
        CORS["CORS Configuration"]
        FilterChain["Spring Security Filter Chain"]
        JWT["JwtAuthenticateFilter"]
    end

    subgraph Controllers ["Controllers"]
        AuthController["AuthController"]
        FoodController["FoodController"]
        CartController["CartController"]
        OrderController["OrderController"]
        AiController["AiAssistantController"]
        NutritionController["NutritionController"]
    end

    subgraph Services ["Core Services"]
        UserService["UserService"]
        FoodService["FoodService"]
        CartService["CartService"]
        OrderService["OrderService"]
    end

    subgraph AssistantEngine ["Assistant Services"]
        AssistantService["AiAssistantService"]
        LlmService["LlmService"]
        ToolRegistry["AiToolRegistry"]
        FoodSearchService["FoodSearchService"]
        MealPlanningService["MealPlanningService"]
        ProposedOrderService["ProposedOrderService"]
        NutritionService["NutritionService"]
    end

    subgraph Data ["Databases & External APIs"]
        MongoDB[("MongoDB Database")]
        S3["AWS S3 Storage"]
        RazorpayClient["Razorpay API"]
        ExternalLLM["Gemini / OpenAI API"]
    end

    Customer --> CORS
    Admin --> CORS
    CORS --> FilterChain --> JWT
    JWT --> Controllers

    AuthController --> UserService --> MongoDB
    FoodController --> FoodService --> MongoDB & S3
    CartController --> CartService --> MongoDB
    OrderController --> OrderService --> MongoDB & RazorpayClient

    AiController --> AssistantService & ProposedOrderService
    NutritionController --> NutritionService --> MongoDB

    AssistantService --> LlmService --> ToolRegistry
    ToolRegistry --> FoodSearchService & MealPlanningService & ProposedOrderService & NutritionService
    FoodSearchService & ProposedOrderService --> MongoDB
    LlmService -.-> ExternalLLM
```

---

## 3. Subsystem Workflows

### 3.1 Ordering Assistant & Tool Calling Flow

When a user interacts with the chatbot widget, requests are processed through backend tools rather than arbitrary database queries:

```mermaid
sequenceDiagram
    autonumber
    actor Customer as User (Browser)
    participant Ctrl as AiAssistantController
    participant Svc as AiAssistantService
    participant LLM as LlmService
    participant Reg as AiToolRegistry
    participant Search as FoodSearchService
    participant Prop as ProposedOrderService
    participant DB as MongoDB

    Customer->>Ctrl: POST /api/ai/chat {"message": "Spicy dinner for two under 500"}
    Ctrl->>Svc: handleChat(request, userId)
    Svc->>DB: Load or initialize conversation entity
    Svc->>LLM: processUserMessage(message, history, userId, sessionId)
    
    note over LLM,Reg: Tool Dispatch: buildMealPlan
    LLM->>Reg: executeTool("buildMealPlan", {budget: 500, numberOfPeople: 2, spice: "spicy"})
    Reg->>Search: searchFoods(criteria)
    Search->>DB: Query foods collection
    DB-->>Search: Return available matching foods
    Reg->>Prop: setProposedOrderItems(userId, sessionId, items)
    Prop->>Prop: Calculate subtotal, delivery (10), tax (10%), macros
    Prop->>DB: Save proposed order
    Prop-->>Reg: Return proposed order summary
    Reg-->>LLM: Return tool response payload
    
    LLM-->>Svc: Execution result (reply text, proposed order, nutrition summary)
    Svc->>DB: Save chat messages
    Svc-->>Ctrl: ChatResponse DTO
    Ctrl-->>Customer: 200 OK (Render chat response + meal cards)
```

#### Tool Registry Definitions
The assistant interacts with the backend using 6 registered tool methods in `AiToolRegistry`:
1. `searchAvailableFoods`: Filters available dishes by query, category, maximum price, vegetarian preference, and spice level.
2. `getFoodDetails`: Looks up dish specifications by ID or name.
3. `getFoodNutrition`: Returns macro details and verification source for a given item.
4. `buildMealPlan`: Selects a combination of dishes for a given number of people fitting a target budget (accounting for delivery and tax).
5. `modifyProposedOrder`: Applies changes (ADD, REMOVE, REPLACE, UPDATE_QTY, CLEAR) to the user's proposed meal.
6. `getProposedOrderSummary`: Retrieves the current proposed meal, verified subtotal, and nutrition metrics.

---

### 3.2 Nutrition Calculation Engine

Macronutrient calculations are computed directly in Java code within `NutritionServiceImpl`:
* **Total Energy and Macros**: Scaled by quantity ordered:
  $$\text{Calories}_{\text{total}} = \sum (\text{calories}_i \times \text{quantity}_i)$$
* **Missing Data Handling**: If any item in a proposed meal does not have verified nutritional values, `isCompleteData` is set to `false`, and the unmeasured dishes are listed in `missingNutritionDishes`. Incomplete totals are never displayed as exact.
* **Auditing**: Items are flagged as either `Verified` (laboratory/restaurant standard) or `Estimate` (recipe estimate).

---

### 3.3 Cart & Payment Safety Workflow

To ensure payment integrity, the assistant operates on a `proposed_orders` collection that is completely separated from the user's active shopping cart:

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Customer
    participant UI as React Frontend
    participant AiCtrl as AiAssistantController
    participant Prop as ProposedOrderService
    participant Cart as CartService
    participant Order as OrderService
    participant Rzp as Razorpay Gateway
    participant DB as MongoDB

    note over Customer,UI: User reviews suggested meal in chat
    Customer->>UI: Clicks "Add Proposed Meal to Cart"
    UI->>AiCtrl: POST /api/ai/proposed-order/transfer-to-cart
    AiCtrl->>Prop: transferToCart(userId, sessionId)
    Prop->>DB: Read items from proposed_orders
    Prop->>Cart: Add items to user's active CartEntity
    Cart->>DB: Save cart
    AiCtrl-->>UI: 200 OK (Cart updated)

    note over Customer,UI: Standard Checkout Flow
    Customer->>UI: Goes to Cart & clicks "Proceed to Checkout"
    Customer->>UI: Fills delivery address & submits order
    UI->>Order: POST /api/orders/create
    Order->>DB: Calculate order amount from database prices
    Order->>Rzp: Create Razorpay order
    Rzp-->>Order: Return razorpayOrderId
    Order->>DB: Save order (paymentStatus: "Pending")
    Order-->>UI: Return order response with razorpayOrderId
    
    Customer->>Rzp: Completes payment in Razorpay modal
    Rzp-->>UI: Returns razorpay_payment_id & signature
    UI->>Order: POST /api/orders/verify
    Order->>Order: Verify HMAC-SHA256 signature
    Order->>DB: Update order status, clear user cart
    Order-->>UI: 200 OK (Payment Verified)
```

---

## 4. Data Models & Entity Relationships

```mermaid
erDiagram
    FoodEntity ||--o{ NutritionInfo : embeds
    FoodEntity ||--o{ OrderItem : references
    FoodEntity ||--o{ ProposedOrderItem : references
    UserEntity ||--o{ CartEntity : owns
    UserEntity ||--o{ OrderEntity : places
    UserEntity ||--o{ ProposedOrderEntity : owns
    UserEntity ||--o{ AiConversationEntity : owns
    ProposedOrderEntity ||--o{ ProposedOrderItem : contains
    ProposedOrderEntity ||--o{ NutritionSummary : embeds
    OrderEntity ||--o{ OrderItem : contains

    FoodEntity {
        string id PK
        string name
        string description
        double price
        string category
        string imageUrl
        boolean available
        boolean isVegetarian
        string spiceLevel
        NutritionInfo nutrition
    }

    NutritionInfo {
        Double calories
        Double protein
        Double carbohydrates
        Double fat
        Double fiber
        Double sugar
        Double servingSize
        string servingUnit
        Boolean isVegetarian
        list allergens
        string dataSource
        Boolean isVerified
    }

    ProposedOrderEntity {
        string id PK
        string userId FK
        string sessionId
        list items
        double subtotal
        double estimatedTax
        double estimatedShipping
        double estimatedTotal
        NutritionSummary nutritionSummary
        Instant updatedAt
    }

    AiConversationEntity {
        string id PK
        string userId FK
        string sessionId
        list messages
        Instant createdAt
        Instant updatedAt
    }

    CartEntity {
        string id PK
        string userId FK
        map items
    }

    OrderEntity {
        string id PK
        string userId FK
        string userAddress
        string phoneNumber
        string email
        list orderedItems
        double amount
        string paymentStatus
        string razorpayOrderId
        string razorpaySignature
        string razorpayPaymentId
        string orderStatus
    }

    UserEntity {
        string id PK
        string name
        string email
        string password
    }
```

---

## 5. Security & Validation Controls

* **Server-side price verification**: Prices supplied by the client or generated in conversation are never trusted during checkout. Final charges are recalculated against database menu prices.
* **User ownership validation**: Conversation and proposed order operations verify that `userId` matches the authenticated JWT principal.
* **Payment signature verification**: Razorpay payment responses are cryptographically verified using HMAC-SHA256 signature checks before orders are fulfilled.
* **Separation of concerns**: The AI engine cannot trigger payment transactions, charge cards, or place finalized orders without explicit user confirmation through the standard checkout flow.

---

## 6. API Route Summary

### Menu & Catalog
* `GET /api/foods`: List all active menu items.
* `GET /api/foods/{id}`: Get details for a single dish.
* `POST /api/foods`: Add dish with image upload to S3 (Admin).
* `DELETE /api/foods/{id}`: Remove dish and delete associated image from S3 (Admin).

### Assistant & Nutrition
* `POST /api/ai/chat`: Process natural-language chat queries and return recommendations.
* `GET /api/ai/conversations/{conversationId}`: Retrieve conversation history.
* `GET /api/ai/proposed-order`: Get current proposed order state.
* `PATCH /api/ai/proposed-order`: Add, remove, update, or replace items in proposed order.
* `DELETE /api/ai/proposed-order`: Clear proposed order.
* `POST /api/ai/proposed-order/transfer-to-cart`: Move proposed order items to active cart.
* `GET /api/nutrition/food/{foodId}`: Fetch nutrition information for a dish.
* `POST /api/nutrition/calculate`: Calculate nutrition totals for a custom set of items.

### Cart & Orders
* `GET /api/cart`: Retrieve current user's cart items.
* `POST /api/cart`: Add item to cart.
* `POST /api/cart/remove`: Decrement or remove item from cart.
* `DELETE /api/cart`: Clear cart.
* `POST /api/orders/create`: Initiate order and create Razorpay payment order.
* `POST /api/orders/verify`: Verify Razorpay payment signature and mark order as paid.
* `GET /api/orders`: Get order history for the authenticated user.
* `GET /api/orders/all`: View all customer orders (Admin).
* `PATCH /api/orders/status/{orderId}`: Update delivery status (Admin).
