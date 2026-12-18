# Meal App

Meal App is a Flutter recipe app for anyone who opens the fridge and cannot decide what to cook. Meals are grouped into categories such as Italian, Quick & Easy, Breakfast and Asian, and each one opens into its ingredients and step-by-step instructions. A filter screen narrows the whole list down to the meals a person can actually eat, and favourites are kept in their own tab.

## What it does

- A category grid, each category with its own colour, opening into its meals
- Meal details with ingredients and numbered preparation steps
- Dietary filters: gluten-free, lactose-free, vegetarian and vegan
- A favourites tab, with a clear empty state when nothing is saved yet
- A navigation drawer and a bottom tab bar for switching between the meal list and favourites
- Duration, complexity (Simple, Challenging, Hard) and affordability shown on every meal card

## Built with

- Flutter and Dart, no third-party packages
- Plain `StatefulWidget` and `setState` for the filter and favourite state
- Local model data in `lib/dummy_data.dart`, with `Category` and `Meal` models in `lib/models`
- Screens in `lib/screens` (categories, meals per category, meal detail, filters, favourites, tabs) and reusable widgets in `lib/widgets`

## My role

A practice project I built while learning Flutter. I wrote the models, the filter logic and the screens, and made all the meal data local so the app runs without a backend.

## Inside the app

The path a user takes through the app, from picking a category to reading the steps and saving a meal for later.

|  |  |  |
|:--:|:--:|:--:|
| <img src="screenshots/01-categories.jpg" width="200" alt="Categories"><br>**Categories** | <img src="screenshots/02-navigation-drawer.jpg" width="200" alt="Navigation drawer"><br>**Navigation drawer** | <img src="screenshots/03-quick-easy-meals.jpg" width="200" alt="Quick & Easy meals"><br>**Quick & Easy meals** |
| <img src="screenshots/04-meal-details.jpg" width="200" alt="Meal details"><br>**Meal details** | <img src="screenshots/05-ingredients-and-steps.jpg" width="200" alt="Ingredients and steps"><br>**Ingredients and steps** | <img src="screenshots/06-last-steps.jpg" width="200" alt="Last steps"><br>**Last steps** |
| <img src="screenshots/07-meal-filters.jpg" width="200" alt="Meal filters"><br>**Meal filters** | <img src="screenshots/08-favorites.jpg" width="200" alt="Favorites"><br>**Favorites** | <img src="screenshots/09-empty-favorites.jpg" width="200" alt="Empty favorites"><br>**Empty favorites** |

## Running it

```bash
flutter pub get
flutter run
```
