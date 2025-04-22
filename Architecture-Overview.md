### 🧱 **Architecture Overview**

```md
# Architecture Overview

This project follows **Clean Architecture** with MVVM principles:

## 🏗️ Layers
- **Presentation Layer:** Jetpack Compose + ViewModels
- **Domain Layer:** Use Cases + Business Logic
- **Data Layer:** Retrofit-based API clients

## 💉 Dependency Injection
- Uses **Hilt** for DI
- ViewModels and Repositories are injected

## 🌐 Networking
- Uses **Retrofit** with Coroutine support
- Error handling via sealed classes

## 📁 Folder Structure
