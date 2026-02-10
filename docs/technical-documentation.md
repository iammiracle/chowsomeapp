# Chowsome Technical Documentation

## 1. Project Overview

Chowsome is a cross-platform mobile application built to streamline the culinary lifecycle. It bridges the gap between recipe discovery, pantry management, and grocery shopping using a seamless, context-aware interface.

---

## 2. Architecture & Tech Stack

### Client-Side (Flutter)

- **Framework:** Flutter (Dart) for high-performance, cross-platform rendering
- **State Management:** `flutter_riverpod` (v2) for reactive, testable state management
- **Navigation:** Navigator 2.0 pattern handling complex unauthorized/authorized flows
- **UI/UX:** Custom design system with transparent overlays, video backgrounds, and hero animations

### Backend (Serverless)

- **Authentication:** Firebase Auth (Email/Password, Google, Apple, Anonymous)
- **Database:** Cloud Firestore (NoSQL) for real-time data synchronization
- **Server-Side Logic:** Cloud Functions (TypeScript) for executing sensitive operations (e.g., recipe parsing)
- **Storage:** Firebase Storage for user-generated content and recipe images

---

## 3. RevenueCat Implementation

We utilize RevenueCat as our subscription infrastructure to abstract away the complexities of cross-platform in-app purchases (IAP).

### SDK Integration

- **Package:** `purchases_flutter` handles strict adherence to StoreKit (iOS) and Google Play Billing (Android) requirements
- **Initialization:** Singleton service initialized on app launch, linking the user's Firebase UID (`appUserID`) to their RevenueCat customer profile. This ensures subscription status persists across devices and reinstalls.

### Entitlement Logic

**Premium Tier:** We map the `"premium"` entitlement ID in the RevenueCat dashboard to app features.

**Feature Gating:**
- Unlimited AI Recipe Imports (vs. 5 free/lifetime)
- Advanced Pantry Management
- Ad-free experience

**Dynamic Paywall:** The paywall UI dynamically fetches `currentOffering` metadata (price, currency, trial duration) from RevenueCat. This allows us to A/B test pricing and copy without releasing new app binaries.

### Code Example (Entitlement Check)

```dart
Future<bool> isPremiumUser() async {
  try {
    CustomerInfo customerInfo = await Purchases.getCustomerInfo();
    return customerInfo.entitlements.all['premium']?.isActive ?? false;
  } catch (e) {
    return false; // Fail-safe to free tier
  }
}
```

---

## 4. Key Technical Features

### Smart Recipe Parsing

The parsing engine normalizes unstructured text from various sources:

- **Regex Heuristics:** Identifies ingredient quantity patterns (e.g., "1/2 cup", "200g")
- **Entity Extraction:** Separates the ingredient name from preparation methods (e.g., "onions, chopped")
- **Standardization:** Maps units to a canonical set for aggregation in the grocery list

### Context-Aware Onboarding

The app adapts its navigation graph based on user input:

- **Dynamic Routing:** A DAG (Directed Acyclic Graph) navigation structure guides users from "Welcome" → "Personalization" → "Auth" based on their specific journey (e.g., cooking for one vs. family)
- **Lifecycle Management:** Utilizes `WidgetsBindingObserver` to handle app resume events, ensuring critical data (like account validity) is re-verified instantly

### Intelligent Pantry System

The application employs set theory to optimize ingredient usage:

- **Inventory Tracking:** Real-time sync of pantry items
- **Matching Algorithm:** Calculates the overlap coefficient between the user's pantry set *P* and a recipe's ingredient set *R*:

```
Score = (|P ∩ R| / |R|) × 100%
```

This ensures users are recommended recipes they can cook now.

### Geo-Location Awareness

*(In Development)*

- **Geofencing:** Uses background location services to detect proximity to grocery stores
- **Proactive Notifications:** Triggers local push notifications when a user enters a geofence and has active items in their aggregated grocery list

---

## 5. Data Models

### Recipe

```dart
class Recipe {
  final String id;
  final String title;
  final List<Ingredient> ingredients;
  final List<Instruction> steps;
  final NutritionData nutrition;
  // ...
}
```

### Grocery List

A consolidated view of required items, aggregated by category (Produce, Dairy, etc.) to optimize the in-store traversal path.

---

## 6. Security & Privacy

- **RLS (Row Level Security):** Firestore Security Rules ensure users can only access their own data
- **Session Management:** Proactive token refreshment on app resume `user.getIdToken(true)` prevents access from deleted/banned accounts
- **Data Minimization:** "Sign in with Apple" and Anonymous Auth allow usage without exposing personal credentials

---

## 7. Future Roadmap

- **Federated Learning:** Local-device model training for personalized taste prediction without data egress
- **Collaborative Shopping:** CRDT (Conflict-free Replicated Data Type) implementation for multi-user grocery list editing

---

## 8. Monetization

### Pricing Structure

| Plan | Price | Annual Value |
|------|-------|--------------|
| Monthly Subscription | $4.99/month | $59.88/year |
| Annual Subscription | $39.99/year | 33% savings |

### Revenue Model

The freemium model allows users to experience core recipe management before committing, while premium features like unlimited meal planning, advanced pantry tracking, and recipe collections drive conversions to paid tiers.
