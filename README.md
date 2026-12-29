# ArabianCommerce API

Backend API for a specialty grocery/commerce platform with cut types, packaging options, delivery zones, pickup locations, order tracking, inventory logs, and FCM push notifications. Built with Django, Django REST Framework, PostgreSQL, Celery, and Docker.

## What's Inside

- **Accounts & Delivery Zones** (`apps/accounts`): Custom `User`, `OTP`, `UserProfile`, `Address`, and `DeliveryZone`.
- **Catalog & Inventory** (`apps/categories`, `apps/products`): `Category`, `SubCategory`, `PackagingType`, `CutType`, `Product`, `ProductCutType`, `ProductPackagingType`, `ProductImage`, `Inventory`, and `InventoryLog`.
- **Cart & Orders** (`apps/orders`): `Cart`, `CartItem`, `PickupLocation`, `Order`, `OrderItem`, and `OrderTracking`.
- **Payments** (`apps/payments`): `PaymentTransaction`.
- **Marketing & Content** (`apps/banners`, `apps/core`, `apps/dashboard`): `Banner`, `Document`, `FAQ`, and dashboard endpoints.
- **Notifications** (`apps/notifications`): `ScheduledNotification`, `Notification`, `UserNotificationPreference`, and `FCMToken`.

## Project Structure

```text
arabiancommerce/
├── apps/
│   ├── accounts/       # User, OTP, UserProfile, Address, DeliveryZone
│   ├── banners/        # Promotional banners
│   ├── categories/     # Category, SubCategory, PackagingType
│   ├── core/           # Document, FAQ
│   ├── dashboard/      # Dashboard endpoints
│   ├── notifications/  # ScheduledNotification, Notification, FCMToken
│   ├── orders/         # Cart, Order, OrderItem, PickupLocation, OrderTracking
│   ├── payments/       # PaymentTransaction
│   └── products/       # Product, CutType, Inventory, InventoryLog
└── requirements.txt
```

## Database Design

```mermaid
erDiagram
    User ||--o| UserProfile : "has"
    User ||--o{ OTP : "verifies"
    User ||--o{ Address : "saves"
    DeliveryZone ||--o{ Address : "covers"

    Category ||--o{ SubCategory : "groups"
    Category ||--o{ Product : "contains"
    SubCategory ||--o{ Product : "contains"
    Product ||--o{ ProductImage : "displays"
    Product ||--o{ ProductCutType : "offers"
    CutType ||--o{ ProductCutType : "used_in"
    Product ||--o{ ProductPackagingType : "packs"
    PackagingType ||--o{ ProductPackagingType : "used_in"
    Product ||--o| Inventory : "tracks"
    Inventory ||--o{ InventoryLog : "logs"

    User ||--o| Cart : "owns"
    Cart ||--o{ CartItem : "holds"
    User ||--o{ Order : "places"
    PickupLocation ||--o{ Order : "fulfills"
    Order ||--o{ OrderItem : "contains"
    Order ||--o{ OrderTracking : "tracks"
    Order ||--o{ PaymentTransaction : "paid_by"
```

## Running Locally

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

---

Built by **Md Shamsuzzaman (Rafi)** | [asyncrafi.github.io](https://asyncrafi.github.io/) | [LinkedIn](https://www.linkedin.com/in/asyncrafi)
