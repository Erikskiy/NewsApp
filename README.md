# 📰 NewsApp (Flutter)

Мобильное приложение на **Flutter** для чтения новостей с категориями, поиском и страницей подробностей.

---

<p align="center">
  <img src="https://github.com/user-attachments/assets/9ec03d0f-db75-4402-91bc-fa10d479e160" width="300"  />
  <img src="https://github.com/user-attachments/assets/efb9c304-d947-433e-add2-0336136985af" width="300"  />
</p>

---

## ✨ Возможности

- 🔎 Поиск новостей
- 🧩 Категории: **News / Sports / Technology / Science / Health / Business / Politic / Weather**
- 📰 Лента “Latest News”
- 📄 Экран подробностей (Information) с описанием
- 🌐 Открытие оригинальной статьи в браузере
- 🔗 Поделиться ссылкой (Share link)

---

## 🧱 Архитектура и структура проекта

Проект разделён на слои:

- `lib/model/` — модели данных (например, данные ответа API)
  - `lib/model/api/api_model.dart`
- `lib/view/` — UI-страницы и виджеты
  - `main_page/` — главная лента
  - `about_news_page/` — экран информации/подробностей
- `lib/view_model/` — логика и состояние
  - `bloc/news_description_bloc.dart` — BLoC (events/state) для работы с данными новости/описания

Точка входа:
- `lib/main.dart` — инициализация `BlocProvider`, userApiKey, запуск приложения.

---

## 🔌 Используемый API

Приложение использует News API:

🔗 https://newsapi.org/

---

## 🔑 Как получить API ключ

1. Перейдите на сайт:
   https://newsapi.org/

2. Нажмите кнопку **Get API Key**

3. Зарегистрируйтесь (это бесплатно)

4. После регистрации вы получите личный API ключ

---

## ⚙️ Как подключить API ключ в проекте

Откройте файл: lib/main.dart

Найдите строку:

```dart
String userApiKey = "PUT_YOUR_API_KEY_HERE";

И замените на ваш настоящий API ключ
