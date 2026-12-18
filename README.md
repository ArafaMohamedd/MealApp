# Meal App

A Flutter recipe app that covers all types of food. Meals are grouped into
categories, you can open a meal for its ingredients and step-by-step
instructions, filter the list to quick and easy meals, and save favourites that
stay in the app.

## Screenshots

|  |  |  |
|:--:|:--:|:--:|
| <img src="screenshots/01-categories.jpg" width="200" alt="Categories"><br>**Categories** | <img src="screenshots/02-navigation-drawer.jpg" width="200" alt="Navigation drawer"><br>**Navigation drawer** | <img src="screenshots/03-quick-easy-meals.jpg" width="200" alt="Quick & Easy meals"><br>**Quick & Easy meals** |
| <img src="screenshots/04-meal-details.jpg" width="200" alt="Meal details"><br>**Meal details** | <img src="screenshots/05-ingredients-and-steps.jpg" width="200" alt="Ingredients and steps"><br>**Ingredients and steps** | <img src="screenshots/06-last-steps.jpg" width="200" alt="Last steps"><br>**Last steps** |
| <img src="screenshots/07-meal-filters.jpg" width="200" alt="Meal filters"><br>**Meal filters** | <img src="screenshots/08-favorites.jpg" width="200" alt="Favorites"><br>**Favorites** | <img src="screenshots/09-empty-favorites.jpg" width="200" alt="Empty favorites"><br>**Empty favorites** |

## Features

- Food categories and a meal list for each one
- Meal details with ingredients and preparation steps
- Filters for quick and easy meals
- Favourites, with an empty state
- Navigation drawer and a tab layout

## Tech stack

- Flutter and Dart
- Local model data (`lib/dummy_data.dart`) and reusable widgets

## Getting started

```bash
flutter pub get
flutter run
```

## Project structure

```
lib/
  models/    Category and meal models
  screens/   Categories, meals, meal details, filters, favourites, tabs
  widgets/   Category tile, meal item, main drawer
```
