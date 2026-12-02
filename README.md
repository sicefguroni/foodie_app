# Foodie

A Flutter food-ordering app with two roles: customers browse a menu, manage a cart, and place delivery orders; admins manage ingredients, menu items, and order status. Data and authentication live in Supabase, with real-time updates on the menu, cart, and orders.

This is a collaborative project. Contributors include [sicefguroni](https://github.com/sicefguroni), [AiraGayle](https://github.com/AiraGayle), and [Karolingg](https://github.com/Karolingg).

## Features

**Customers**

- Email and password sign-up and sign-in, including a profile photo (camera or photo library)
- Browse the menu by category (Mains, Appetizers, Pastries, Beverages) and search by name, description, or category
- Add items to a cart, select items to check out, and place an order with a delivery address and date
- Pick a delivery address on an OpenStreetMap view, with Nominatim search (the map’s default center is in the Cebu area)
- Track orders in tabs: Pending, Accepted, To Deliver, and Completed
- View and edit a customer profile

**Admins**

- Sign in with email and password; access is limited to users present in the `admins` table
- Manage ingredient inventory by category (Vegetables, Protein, Liquids, Condiments, Baking Essentials)
- Add and edit menu items, including a photo, category, price, and a recipe that links ingredients and checks stock
- Review customer orders and move them through Pending, Accepted, To Deliver, Completed, or Denied

The app UI is laid out for a phone-sized screen. On desktop, startup sets the window to 360×800.

## Tech stack

- Flutter / Dart (SDK `^3.5.4`)
- [Supabase](https://supabase.com/) for Auth, Postgres, Storage, and Realtime
- [flutter_map](https://pub.dev/packages/flutter_map) and the Nominatim API for address search
- [image_picker](https://pub.dev/packages/image_picker) for profile and food photos
- [flutter_dotenv](https://pub.dev/packages/flutter_dotenv) for local secrets

Supabase tables used by the app: `customers`, `admins`, `products`, `ingredients`, `recipes`, `cart_items`, `orders`, and `order_items`. Storage buckets: `user-images` and `food-images`. Realtime channels listen on `products`, `ingredients`, `cart_items`, and `orders`.

## Run locally

You need the [Flutter SDK](https://docs.flutter.dev/get-started/install) (a Dart SDK that satisfies `^3.5.4`) and a Supabase project with the tables and storage buckets above.

1. Clone the repo and install packages:

   ```bash
   git clone https://github.com/sicefguroni/foodie_app.git
   cd foodie_app
   flutter pub get
   ```

2. Create a `.env` file in the project root (this file is gitignored). The app loads it as a Flutter asset:

   ```bash
   SUPABASE_URL=your_supabase_project_url
   SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

3. Run the app on a connected device, emulator, or desktop target:

   ```bash
   flutter run
   ```

Admin accounts must already exist in the `admins` table of your Supabase project. Customer accounts are created through the in-app sign-up flow.

## Project structure

```text
lib/
├── main.dart                 # Loads .env, initializes Supabase, starts the app
├── auth/                     # Email/password auth helpers (and an unused auth gate)
├── UI_pages/
│   ├── Opening/              # Splash, role choice, customer sign-up, sign-in
│   ├── Customer/             # Home, cart, checkout, orders, profile
│   ├── Admin/                # Ingredients, food, orders, denied orders, profile
│   ├── AddressPicker.dart    # Map + Nominatim address search
│   ├── Schemas/              # Food, Ingredient, and Order models
│   └── Templates/            # Add/edit food and ingredient forms
├── utilities/                # Shared UI, color palette, and Supabase-backed cards
├── images/                   # In-app assets (backgrounds, buttons, default avatars)
└── font/                     # Poppins and Inter
```

Platform runners are under `android/`, `ios/`, `web/`, `windows/`, `linux/`, and `macos/`.
