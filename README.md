# Mariner — Boat & Motor Store Website / Сайт магазина «Маринер»

---

## English

A single-page website for "Mariner", a boat, watercraft and outboard motor store in Saratov, Russia. Built with plain HTML, CSS and JavaScript — no frameworks, no build step.

### Features

- Sticky navigation with smooth scrolling to sections
- Animated brand ticker (infinite seamless scroll)
- "Porthole" brands showcase with links to manufacturer sites
- HIDEA motors catalog — cards are generated dynamically from a JavaScript array
- Modal window with full specs for each motor
- "Open / Closed" badge that updates automatically based on the current day and time
- Click-to-copy phone numbers (Clipboard API with a fallback for older browsers)
- Fade-in animations on scroll via IntersectionObserver
- Automatic light theme via the CSS prefers-color-scheme media query
- Fully responsive layout for mobile devices

### Tech stack

- HTML5
- CSS3 (custom properties, grid, flexbox, clip-path, animations)
- Vanilla JavaScript (no libraries)
- The logo is embedded directly in the JS file as a base64 data URL, so no separate image request is needed

### Browser APIs used

- IntersectionObserver — tracks when elements enter the viewport to trigger fade-in animations
- Clipboard API — copies phone numbers to the clipboard
- classList — toggles CSS classes to open the modal and switch the open/closed badge
- querySelectorAll — finds all phone links to attach click handlers in one pass

### Project structure

- index.html — page markup
- style.css — all styles, including the light theme
- script.js — logo, motor catalog, card rendering, modal, badge logic, copy-to-clipboard

### How to run

Just open index.html in any modern browser. No server or installation required.

### Author

Bogdan Dubovitsky. The project was created as a commercial order for the store and as a final educational work.

---

## Русский

Одностраничный сайт для магазина «Маринер» в Саратове — катера, лодки и подвесные моторы. Сделан на чистом HTML, CSS и JavaScript, без фреймворков и сборки.

### Возможности

- Прилипающая навигация с плавной прокруткой к секциям
- Анимированная бегущая строка с брендами (бесшовная зацикленная прокрутка)
- Витрина брендов в виде иллюминатора со ссылками на сайты производителей
- Каталог моторов HIDEA — карточки создаются динамически из массива в JavaScript
- Модальное окно с полными характеристиками каждого мотора
- Бейдж «Открыто / Закрыто», который сам обновляется по текущему дню и времени
- Копирование номеров телефона по клику (Clipboard API с запасным методом для старых браузеров)
- Плавное появление блоков при прокрутке через IntersectionObserver
- Автоматическая светлая тема через CSS-функцию prefers-color-scheme
- Адаптивная вёрстка под мобильные устройства

### Технологии

- HTML5
- CSS3 (переменные, grid, flexbox, clip-path, анимации)
- Чистый JavaScript (без библиотек)
- Логотип встроен прямо в JS-файл как base64 data URL — отдельная загрузка картинки не нужна

### Используемые Browser API

- IntersectionObserver — отслеживает появление элементов в зоне видимости для анимации
- Clipboard API — копирует номера телефонов в буфер обмена
- classList — переключает CSS-классы для открытия модального окна и смены бейджа «Открыто/Закрыто»
- querySelectorAll — находит все телефонные ссылки и навешивает обработчики за один проход

### Структура проекта

- index.html — разметка страницы
- style.css — все стили, включая светлую тему
- script.js — логотип, каталог моторов, отрисовка карточек, модальное окно, логика бейджа, копирование номера

### Как запустить

Просто откройте index.html в любом современном браузере. Сервер и установка не нужны.

### Автор

Богдан Дубовицкий. Проект создан как коммерческий заказ для магазина и как итоговая учебная работа.
