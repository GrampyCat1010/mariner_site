# Mariner — Boat & Motor Store Website / Сайт магазина «Маринер»

A single-page website for "Mariner" — a boat, watercraft and outboard motor store in Saratov, Russia.
Одностраничный сайт магазина водной техники «Маринер» (Саратов): катера, лодки, подвесные моторы.

Live demo / Демо: https://grampycat1010.github.io/mariner_site/

Built with plain HTML, CSS and JavaScript — no frameworks, no build step.
Сделан на чистом HTML, CSS и JavaScript — без фреймворков и сборки.

---

## English

### Features

- Sticky navigation with smooth scrolling to sections (#brands, #hidea, #about-us, #our-contacts)
- Animated brand ticker with seamless infinite scroll
- "Porthole" brand showcase linking to official distributors in Russia
- HIDEA motor catalog — cards are generated dynamically from a JavaScript array
- Modal window with full specs for each motor
- "Open / Closed" badge that updates automatically based on the current day and time
- Click-to-copy for phone numbers, address and opening hours, with a toast notification
- Fade-in animations on scroll via IntersectionObserver
- Automatic light theme via the CSS prefers-color-scheme media query
- Fully responsive layout for mobile devices

### Tech stack

- HTML5
- CSS3 — custom properties, grid, flexbox, clip-path, animations, media queries
- Vanilla JavaScript — no libraries
- The logo is embedded directly in the JS file as a base64 data URL, so no separate image request is needed

### Built-in Browser APIs used (not third-party libraries)

- IntersectionObserver — detects when elements enter the viewport to trigger fade-in animations
- Clipboard API (navigator.clipboard) — copies phone, address and hours to the clipboard, with a textarea + execCommand fallback for older browsers
- classList — toggles CSS classes to open the modal and switch the open/closed badge
- querySelectorAll / getElementById — finds elements in the DOM
- setInterval and Date — timer and current-time logic for the open/closed badge

### Project structure

- index.html — page markup (fully commented)
- style.css — all styles, including the light theme (fully commented)
- script.js — logo, motor catalog, card rendering, modal, badge logic, copy-to-clipboard (fully commented)

### How to run

Open index.html in any modern browser. No server or installation required.

### Author

Bogdan Dubovitsky. Created as a commercial order for the store and as a final educational project.

---

## Русский

### Возможности

- Прилипающая навигация с плавной прокруткой к секциям (#brands, #hidea, #about-us, #our-contacts)
- Анимированная бегущая строка с брендами (бесшовная зацикленная прокрутка)
- Витрина брендов в виде иллюминатора со ссылками на официальных дистрибьюторов в России
- Каталог моторов HIDEA — карточки создаются динамически из массива в JavaScript
- Модальное окно с полными характеристиками каждого мотора
- Бейдж «Открыто / Закрыто», который сам обновляется по текущему дню и времени
- Копирование телефона, адреса и времени работы по клику со всплывающим уведомлением
- Плавное появление блоков при прокрутке через IntersectionObserver
- Автоматическая светлая тема через CSS-функцию prefers-color-scheme
- Адаптивная вёрстка под мобильные устройства

### Технологии

- HTML5
- CSS3 — переменные, grid, flexbox, clip-path, анимации, медиа-запросы
- Чистый JavaScript — без библиотек
- Логотип встроен прямо в JS-файл как base64 data URL — отдельная загрузка картинки не нужна

### Используемые встроенные Browser API (не сторонние библиотеки)

- IntersectionObserver — отслеживает появление элементов в зоне видимости для анимации
- Clipboard API (navigator.clipboard) — копирует телефон, адрес и время работы в буфер; для старых браузеров есть запасной метод через textarea + execCommand
- classList — переключает CSS-классы для открытия модального окна и смены бейджа «Открыто/Закрыто»
- querySelectorAll / getElementById — поиск элементов в DOM
- setInterval и Date — таймер и работа со временем для бейджа «Открыто/Закрыто»

### Структура проекта

- index.html — разметка страницы (полностью прокомментирована)
- style.css — все стили, включая светлую тему (полностью прокомментировано)
- script.js — логотип, каталог моторов, отрисовка карточек, модальное окно, логика бейджа, копирование (полностью прокомментировано)

### Как запустить

Откройте index.html в любом современном браузере. Сервер и установка не нужны.

### Автор

Богдан Дубовицкий. Проект создан как коммерческий заказ для магазина и как итоговая учебная работа.
