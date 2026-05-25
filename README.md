# RUCafe (Rutgers Cafe)

An Android ordering app for a campus cafe. Customers can build a cart with coffee and donuts, review totals with sales tax, place orders, and view or manage submitted store orders—all from a single mobile app.

Built as a Software Methodology course project using Java and the Android SDK.

## Features

- **Coffee ordering** — Choose cup size (Short, Tall, Grande, Venti), optional toppings, and quantity with live subtotal updates.
- **Donut ordering** — Browse 12 donut varieties in a scrollable menu with images, select quantity, and add items to the cart.
- **Current order (cart)** — Review items, see subtotal / sales tax / total, remove items, and place the order.
- **Store orders** — View all placed orders by order number, inspect line items, and remove orders from the store queue.
- **Smart cart merging** — Identical coffee or donut items are combined and quantities are updated automatically.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Language | Java 16 |
| Platform | Android (min SDK 24, target SDK 32) |
| UI | XML layouts, AppCompat, Material Components |
| Lists | RecyclerView, ListView, Spinner |
| Data binding | AndroidX Data Binding (`ObservableArrayList`) |
| Build | Gradle 7.5, Android Gradle Plugin 7.4.1 |

## Project Structure

```
RUCafe/
├── app/
│   └── src/main/
│       ├── java/project5/project5/   # Application logic
│       │   ├── MainActivity.java     # Home / navigation hub
│       │   ├── CoffeeOrder.java      # Coffee menu screen
│       │   ├── DonutOrder.java       # Donut menu screen
│       │   ├── CurrentOrder.java     # Shopping cart
│       │   ├── StoreOrders.java      # Placed orders view
│       │   ├── Coffee.java           # Coffee model & pricing
│       │   ├── Donut.java            # Donut model & pricing
│       │   ├── MenuItem.java         # Abstract menu item
│       │   └── Order.java            # Order model
│       └── res/                      # Layouts, strings, drawables
├── build.gradle
├── settings.gradle
└── gradle/
```

## Prerequisites

- [Android Studio](https://developer.android.com/studio) (recommended: Hedgehog or newer)
- JDK 16+
- Android SDK with API level 32

## Getting Started

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd RUCafe
   ```

2. **Open in Android Studio**

   Open the project folder and let Gradle sync. Android Studio will generate `local.properties` automatically with your local SDK path—this file is gitignored and should never be committed.

3. **Run the app**

   - Connect a physical device with USB debugging enabled, or
   - Start an Android emulator (API 24+)

   Click **Run** in Android Studio, or from the project root:

   ```bash
   ./gradlew installDebug
   ```

## App Flow

```
MainActivity
├── Coffee Order  → add customized coffee to cart
├── Donut Order   → add donuts to cart
├── Current Order → review cart, place order
└── Store Orders  → view / remove submitted orders
```

Orders are stored in memory for the current app session. Data is not persisted across app restarts.

## Menu & Pricing

### Coffee

| Size | Base Price |
|------|------------|
| Short | $1.89 |
| Tall | $2.29 |
| Grande | $2.69 |
| Venti | $3.09 |

**Toppings** (+$0.30 each): Sweet Cream, French Vanilla, Irish Cream, Caramel, Mocha

### Donuts

| Type | Price |
|------|-------|
| Yeast Donut | $1.59 |
| Cake Donut | $1.79 |
| Donut Holes | $0.39 |

**Sales tax:** 6.625% (New Jersey rate), applied at checkout.

## Environment Variables

This project does **not** use environment variables, API keys, or external services. All configuration is handled locally:

- **Pricing and tax** are defined as constants in the Java source files.
- **Android SDK path** is read from `local.properties`, which is generated locally by Android Studio and excluded from version control.

If you extend this project with backend services or signing credentials in the future, keep secrets out of the repo:

| File / variable | Purpose | Committed? |
|-----------------|---------|------------|
| `local.properties` | Local Android SDK path | No (gitignored) |
| `*.keystore` / `*.jks` | App signing keys | No (gitignored) |
| `.env` | Optional env config | No (gitignored) |
| `gradle.properties` (signing) | Release signing passwords | No — use local overrides only |

Never commit real credentials, keystore files, or machine-specific paths.

## Running Tests

```bash
# Unit tests
./gradlew test

# Instrumented tests (requires emulator or device)
./gradlew connectedAndroidTest
```

## Authors

- Zain Chalisa
- Nana Afriyie

## License

This project was developed for academic coursework. All rights reserved unless otherwise specified by the authors.
