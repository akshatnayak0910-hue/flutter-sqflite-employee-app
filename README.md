# Flutter Sqflite Employee App

A simple Employee Management App built using Flutter and Dart.

This project demonstrates the basic concepts of Flutter development such as:

* Sqflite package usage
* SQLite local database integration
* Insert and Fetch operations
* TextEditingController
* StatefulWidget
* ListView.builder
* UI design using TextField, ElevatedButton, and Scaffold

## Features

✔ Add employee data
✔ Store data locally using SQLite
✔ Fetch and display employee list
✔ Auto-increment employee ID
✔ Clean and simple UI
✔ Responsive design
✔ Beginner-friendly Flutter project

## Technologies Used

* Flutter
* Dart
* Material Design
* Sqflite Package
* Path Package

## Required Dependencies

Add these packages inside your `pubspec.yaml` file:

```yaml id="sql002"
dependencies:
  flutter:
    sdk: flutter
  sqflite: ^2.3.3
  path: ^1.9.0
```

Then run:

```bash id="sql003"
flutter pub get
```

## Database Used

This project uses SQLite local database with the following table:

### Table Name: `emp`

```sql id="sql004"
CREATE TABLE emp(
  empid INTEGER PRIMARY KEY AUTOINCREMENT,
  empname TEXT,
  empmobile TEXT
)
```

## Output Screen

The app contains:

* AppBar with title
* Name input field
* Mobile number input field
* Add Employee button
* Employee list display
* Auto-generated employee ID

## Author

**Akshat Nayak**
