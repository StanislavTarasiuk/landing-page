## Figmaland Landing Page – Огляд HTML

У цій папці розміщено статичну landing page, зібрану лише на чистому HTML (без CSS і JavaScript). Головний документ — `index.html`. Він описує багатосекційну маркетингову сторінку за мотивами дизайну Figmaland.

### Що таке `index.html`
`index.html` — це семантичний і доступний HTML‑документ, який структурує landing page на зрозумілі орієнтири: Header, Hero, Features, media preview, promo blocks, Newsletter, Partners, Testimonials, Pricing, Contact та Footer. Стилі та інтерактивність навмисно відсутні, щоб розмітка була максимально прозорою й портативною.

### Загальна структура (зверху → вниз)
- `<!doctype html>` + `<html lang="en">` — корінь документа
- `<head>`: кодування, в’юпорт, заголовок сторінки
- `<body>`
  - `<header>` → головна навігація
  - `#home` → Hero‑заголовок і CTA
  - `#features` → вступ + список Features і окремий підрозділ “Fastest way to organize” (поза списком)
  - `#video` → media preview продуктового відео (зображення + підпис)
  - `#prototyping` → чергування ілюстрації та тексту про швидке прототипування
  - `#newsletter` → Newsletter форма
  - `#partners` → список Partners/логотипів
  - `#testimonials` → Testimonials CTA
  - `#pricing` → три Pricing плани
  - `#contact` → Contact форма + контакти + карта + соцмережі
  - `<footer>` → Footer‑навігація та копірайт

Кожна секція має власний `id` для внутрішньої навігації з меню шапки та футера.

### Оперні точки та структурні елементи
- `header`, `nav` (із `aria-label`): головна та футерна навігації
- `section` (із `id`, `aria-labelledby`): логічні блоки контенту
- `h1`–`h3`: ієрархія заголовків
- `footer`: нижня частина сайту
- `address`: поштова адреса та контакти (у секції Contact)
- `figure` + `img` + `figcaption`: media preview (відео, карта)
- `blockquote`/`cite` (було в попередній версії): для цитованих Testimonials; можна повернути за потреби

### Списки та групування
- `ul`/`li`: меню навігації, список Features, Partners, контейнер Pricing, список контактної інформації
- Вкладені `ul` у Pricing для переліку можливостей

### Форми та інтеракції
- `form` з `label` + `input type="email"` у `#newsletter`
- `form` з `label` + `input`/`textarea` у `#contact`
- `button` для дій на кшталт “Order Now”, “Send”; посилання‑`CTA` оформлені як звичайні `<a>`

### Посилання та дії
- Внутрішні якорі (`href="#section-id"`) для навігації сторінкою
- Контактні посилання: `mailto:` і `tel:`
- Заглушки на зовнішні/соціальні посилання (Twitter/Facebook/Instagram)

### Примітки з доступності (a11y)
- `aria-label` для навігацій та списків соціальних лінків
- `aria-labelledby` пов’язує заголовки секцій з контейнерами
- Описовий `alt` для зображень (заміни плейсхолдери на реальні активи)
- Підписані поля форм (`label for`)

### Деталі блоків
- `header > nav`:
  - Назва бренду і головне меню (`Home`, `Product`, `Pricing`, `About`, `Contact`)
  - Додатковий список соцмереж
- `#home` (Hero):
  - Головний заголовок (`h1`), підзаголовок і дві `CTA` (`Try For Free`, `Learn More`)
- `#features`:
  - Заголовок секції (`h2`) і вступний абзац
  - Список Features (`ul.feature-list`) із трьох пунктів: OpenType features, Design with real data, Fastest way to take action
  - Окремий підрозділ `#organize` (поза списком): “Fastest way to organize” з текстом та ілюстрацією
- `#video`:
  - Заголовок і `figure` з media preview та `figcaption`
- `#prototyping`:
  - Promo‑блок із ілюстрацією та описом швидкого прототипування
- `#newsletter`:
  - Невелика Newsletter‑форма: поле email + кнопка
- `#partners`:
  - Заголовок, вступ і список Partners (можна замінити на логотипи)
- `#testimonials`:
  - Заголовок, короткий опис і посилання “More Testimonials”
- `#pricing`:
  - Заголовок, вступ і три `article`: FREE, STANDARD, BUSINESS
  - Кожен план містить опис, price text, список можливостей (`ul`) і кнопку замовлення
- `#contact`:
  - Ліворуч: форма (ім’я, email, повідомлення)
  - Праворуч: контакти (адреса, телефон, email), карта та соцмережі
- `footer`:
  - Три колонки навігації (Pages, Trending, Social) і копірайт

### Перелік тегів (за категоріями)
- Документ: `html`, `head`, `meta`, `title`, `body`
- Оперні точки: `header`, `nav`, `section`, `footer`
- Заголовки/текст: `h1`, `h2`, `h3`, `p`, `strong`, `cite` (за потреби для цитат)
- Групування: `ul`, `li`, `div`
- Медіа: `figure`, `img`, `figcaption`
- Форми: `form`, `label`, `input`, `textarea`, `button`
- Контакти/посилання: `address`, `a` (`mailto:`, `tel:`, внутрішні якорі)

### Як адаптувати/розширити
- Замініть плейсхолдери зображень (`src=""` або тимчасові URL) на реальні
- Додайте CSS для макета і стилів (flex/grid, типографіка, кнопки)
- Додайте JS для інтерактивності (бургер‑меню, обробка форм, плавний скрол)
- Замість назв партнерів використайте SVG‑логотипи; для відгуків можна знову додати `blockquote/cite`

Цей файл документує структуру та семантику, щоби ви могли стилізувати й розвивати сторінку, не порушуючи змістовну організацію HTML.


