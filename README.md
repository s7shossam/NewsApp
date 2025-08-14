
# 📰 NewsApp

A Flutter application that fetches and displays the latest news headlines using **Clean Architecture**, **SOLID principles**, and common design patterns.  
This project serves as a practical example of implementing a scalable and maintainable architecture in Flutter.

## 📌 Repository Link
[GitHub Repository](https://github.com/s7shossam/NewsApp.git)

---

## 📱 Features
- Fetch news articles from a public API (e.g., News API).
- Display a list of articles with title, image, and date.
- View full article details on a separate screen.
- Responsive and clean UI.
- Loading indicator while fetching data.
- Error handling with appropriate messages.
- **Bonus:** Optional search bar and offline caching.

---

## 🏗 Architecture Overview

The app follows **Clean Architecture** with 3 layers:

### **1. Domain Layer**
- **Entities**: Core business models.
- **Use Cases**: Application-specific business rules.
- **Repository Interfaces**: Abstract contracts for data access.

### **2. Data Layer**
- **Models (DTOs)**: Map API JSON to Dart objects.
- **Repository Implementations**: Fetch and manage data from API.
- **API Service**: Singleton HTTP client.

### **3. Presentation Layer**
- **UI Screens**: Built with Flutter widgets.
- **State Management**: Using Bloc.
- **Widgets**: Reusable UI components.

---

## 🧩 Design Patterns Used
- **Repository Pattern** – separates business logic from data sources.
- **Factory/Mapper Pattern** – converts API JSON to domain entities.
- **Singleton Pattern** – API service instance.
- **Dependency Injection** – decouples components.

---

## 🧠 SOLID Principles Applied
- **S**: Each class has a single responsibility (e.g., `NewsRepository` only handles data fetching).
- **O**: Code is open for extension, closed for modification (adding new features without changing existing code).
- **L**: Interfaces and abstractions are substitutable for their implementations.
- **I**: Segregated interfaces – no "fat" interfaces.
- **D**: High-level modules depend on abstractions, not concretions.

---

## 📂 Folder Structure

```
lib/
 └── core/
 └── features/
     └── show_news/
         ├── data/
         │   ├── models/
         │   ├── repositories/
         │   └── services/
         ├── domain/
         │   ├── entities/
         │   ├── repositories/
         │   └── usecases/
         └── presentation/
             ├── bloc/
             ├── screens/
             └── widgets/
```

---

## 🚀 Getting Started

### **Prerequisites**
- Flutter SDK installed ([Installation Guide](https://flutter.dev/docs/get-started/install))
- News API key ([NewsAPI.org](https://newsapi.org))

### **Run the App**
```bash
git clone https://github.com/s7shossam/NewsApp.git
cd NewsApp
flutter pub get
flutter run
```

---

## 📜 License
This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.
