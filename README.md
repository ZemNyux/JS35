# 🎓 JS35 — Список студентов на Firebase Firestore

<div align="center">

![JavaScript](https://img.shields.io/badge/JavaScript-ES%20Modules-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Webpack](https://img.shields.io/badge/bundler-Webpack-8DD6F9?style=flat-square&logo=webpack&logoColor=black)

</div>

Домашнее задание №35: **realtime-приложение «Список студентов»** на чистом JavaScript с базой **Firebase Firestore**. Без фреймворков и сборщиков логики — ES-модули прямо из CDN, данные живут в облаке и обновляются у всех клиентов в реальном времени.

## ✨ Функционал

- **Добавление студента**: имя, возраст, группа, средний бал — форма в один ряд, отзывчивая вёрстка (`grid` + медиа-запрос для мобильных)
- **Класс `Student` с валидацией**: имя не пустое, возраст 14–100 (целое), группа обязательна, бал 0–12 с округлением до 2 знаков — ошибки всплывают пользователю
- **Реалтайм через `onSnapshot`**: список перерисовывается автоматически при каждом изменении коллекции — открыл в двух вкладках, увидел синхронизацию
- **Сортировка по имени** (`orderBy("name")`) прямо в запросе Firestore
- **Безопасный вывод**: экранирование `&`, `<`, `>` перед вставкой в `innerHTML` — XSS через имя студента не пройдёт
- **Серверная метка времени** (`serverTimestamp()`) у каждой записи

## 📂 Структура

```
JS35/
├── index.html          # всё приложение: разметка, стили и логика Firestore
├── 404.html            # страница ошибки
├── js/app.js           # каркас webpack-сборки
├── css/                # стили шаблона
├── webpack.common.js   # конфиги webpack (dev/prod)
└── package.json        # npm start / npm run build
```

> Логика задания целиком в `index.html` (модульный `<script type="module">`); webpack-файлы — шаблон обёртки от курса.

## 🚀 Запуск

Нужен только браузер — Firebase SDK подключается с CDN:

```bash
# вариант 1: просто открыть index.html
# вариант 2: через webpack dev-сервер из шаблона
npm install
npm start
```

## 💡 Заметки из практики

- Firestore здесь — **cloud Firestore**, а не Realtime Database: `collection` + `addDoc` на запись, `query` + `onSnapshot` на чтение
- Валидация вынесена в **конструктор класса** — объект просто невозможно создать с мусорными данными, UI-слой остаётся тонким
- Проект с `firebase`-конфигом в клиенте — стандартно для таких д/з: правила безопасности настраиваются в консоли Firebase, а не в коде

## 🔗 Связанные проекты

| Репозиторий | Тема |
|---|---|
| [repository-firebase](https://github.com/ZemNyux/repository-firebase) | Firebase из C# |
| [JS](https://github.com/ZemNyux/JS) | Полный курс JavaScript |
| [React](https://github.com/ZemNyux/React) | 26 заданий того же курса на React |

---

<div align="center">
<i>IT STEP Academy · София · Backend направление</i>
</div>
