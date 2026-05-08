# BookStore Ecommerce - Microservices

Welcome to the BookStore Ecommerce project! This repository contains the backend for a comprehensive e-commerce platform dedicated to a Book Store, built using a modern **Microservices Architecture**.

## 🏗️ Architecture & Branching Strategy

This repository is organized so that each individual microservice has its own dedicated feature branch. This keeps the codebase isolated, maintainable, and aligned with microservice principles.

To view the code for a specific service, please switch to the corresponding branch:

- **`feature/user-service`**: Handles user registration, authentication, and user profile management.
- **`feature/product-service`**: Manages the catalog of books, inventory, and product details.
- **`feature/cart-service`**: Handles the shopping cart functionality for users.
- **`feature/order-service`**: Processes customer orders, payment workflows, and order history.
- **`feature/customer-service`**: Manages customer-specific data and address details.
- **`feature/wishlist-service`**: Enables customers to save books to their wishlist for future purchase.
- **`feature/feedback-service`**: Handles reviews, ratings, and feedback for products.
- **`feature/notification-service`**: Manages asynchronous notifications, such as order confirmation emails or alerts.

The `main` and `develop` branches are used for overall repository documentation and integration purposes.

## 🚀 Getting Started

To explore a specific microservice, clone the repository and switch to the desired branch:

```bash
git clone https://github.com/Tanmay0Bhosale/BookStoreEcommerce-Microservices.git
cd BookStoreEcommerce-Microservices

# Example: Switch to the Product Service
git checkout feature/product-service
```

*(Each branch may contain its own setup instructions specific to the technology stack used for that service).*

## 🤝 Contribution

Contributions are welcome! Please create a feature branch off of `develop` and submit a Pull Request.
