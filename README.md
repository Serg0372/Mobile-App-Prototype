cat << 'EOF' > README.md
# 📱 Mobile-App-Prototype

Адаптивний лендінг-прототип мобільного застосунку, реалізований у стилі Mobile First із фокусом на продуктивність, доступність (A11y) та деплой на GitHub Pages.

- **Live Demo:** https://serg0372.github.io/Mobile-App-Prototype/
- **Repository:** https://github.com/Serg0372/Mobile-App-Prototype
- **Figma:** [Макет сайту Mobile-App-Prototype]([https://www.figma.com/design/EGWkz3R5VNH5CSQDSArWMo/x-%E2%9C%85-WatchCharm--Copy-?node-id=0-1&p=f&t=kzSg3zdW39Li7zvL-0](https://www.figma.com/design/k0KGs1KxY0ehBWU3I1kPaj/x-%E2%9C%85-Done--Mobile-App-Prototype--Copy-?t=xuJ8rbAZPRo1spGf-0))

## 📊 Результати аудиту (PageSpeed Insights)

Звіт від **29.12.2026 (22:23:13)** ([десктопний звіт](https://pagespeed.web.dev/analysis/https-serg0372-github-io-Mobile-App-Prototype/15uj7j6swh8narr7jugc5c?form_factor=desktop)):

| Метрика | Мобільна версія | Десктопна версія |
| :--- | :---: | :---: |
| Ефективність | 97 | 100 |
| Доступність | 100 | 100 |
| Оптимальні методи | 100 | 96 |
| Оптимізація пошукових систем | 100 | 100 |
| Агентний вебперегляд | 2/2 | 2/2 |

### Примітка щодо аудиту

- **Доступність та інфраструктура:** частково обмежені вихідним макетом/контрастом і логікою рендерингу; TTL кешування статичних ресурсів визначається GitHub Pages і не змінюється на рівні вихідного коду.

## 🌐 Інфраструктурні особливості

- **Кешування (TTL):** тривалість кешування статичних ресурсів визначається інфраструктурою GitHub Pages і не змінюється на рівні вихідного коду проєкту.

## 🎯 Ключові цілі

- **Mobile First:** проєктування інтерфейсу від мобільного екрана до десктопа.
- **Performance:** використання `.webp`, контроль CLS (`0.004`) та мінімізація збірки.
- **A11y & SEO:** семантична розмітка та базові метадані.

## 🛠 Технологічний стек

- **HTML5 / CSS3** — адаптивна верстка, кастомні шрифти (`Inter` `.woff2`), SVG-спрайти.
- **JavaScript** — інтерактивність інтерфейсу.
- **Збірка та деплой** — Vite, GitHub Pages.

## 🚀 Технічні особливості

- **Hero & Media:** адаптивні зображення `srcset` (`1x`, `2x`) у форматі WebP.
- **Features & Team:** секції можливостей і команди з оптимізованою графікою.
- **Layout Stability:** низький зсув макета (`CLS: 0.004`, основний внесок у `<p class="features-text">`).

## 📁 Структура проєкту

```text
├── public/
│   ├── favicon/        # Favicon і Web App Manifest
│   ├── fonts/          # Локальні шрифти WOFF2
│   └── icons/          # SVG-спрайт
├── src/
│   ├── css/            # base, components, layout, sections
│   ├── img/            # Оптимізовані WebP-зображення
│   ├── partials/       # HTML-партіали секцій, хедера, футера, меню та модалки
│   └── main.js         # Точка входу та логіка інтерфейсу
├── index.html
├── package.json
└── vite.config.js
