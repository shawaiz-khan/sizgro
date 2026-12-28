# Sizgro: Android Grocery App

Sizgro is a native Android grocery app written in Java with Firebase. Shoppers and sellers share one app, and each account opens the right home screen after login.

Read the [Sizgro case study](https://www.heyshawaiz.com/work/sizgro) for screenshots and design decisions.

## Features

**Shoppers**
- Search products by name and open product pages
- Add products to a cart or buy one straight away
- Check out with a delivery address and a payment option

**Sellers**
- See only their own products
- Add, edit and delete products in six categories

Product changes reach shoppers in real time through Firebase Realtime Database.

## Tech stack

- Java 11 and XML layouts
- Firebase Authentication (email and password)
- Firebase Realtime Database
- Gradle with Kotlin DSL
- Minimum SDK 24, target SDK 36

## Getting started

1. Clone the repository:
   ```bash
   git clone https://github.com/shawaiz-khan/sizgro.git
   ```
2. Open the project in Android Studio and let Gradle sync.
3. To use your own Firebase project, enable email/password sign-in and Realtime Database, replace `app/google-services.json`, and update the database URL in the activity classes.
4. Run the `app` configuration on an emulator or a device with Android 7.0 or later.

## Current limitations

- The cart is kept in memory, so it clears when the app closes.
- Checkout shows a confirmation, but orders are not saved and no payment is taken.

## License

See [LICENSE](LICENSE).

## Author

Built by [Shawaiz Khan](https://www.heyshawaiz.com/), freelance web, mobile and AI developer.
