## Figmaland Landing Page – Огляд HTML

У цій папці розміщено статичну landing page, зібрану лише на чистому HTML (без CSS і JavaScript). Головний документ — `index.html`. Він описує багатосекційну маркетингову сторінку за мотивами дизайну Figmaland.

### Що таке `index.html`
`index.html` — це семантичний HTML‑документ, який структурує landing page на зрозумілі блоки: Hero (з топ‑навігацією), Features, media preview (відео), promo block, Newsletter, Partners, Testimonials, Pricing, Contact та Footer. Стилі та JavaScript відсутні, розмітка зрозуміла й портативна.

### Загальна структура (зверху → вниз)
- `<!doctype html>` + `<html lang="en">` — корінь документа
- `<head>`: заголовок сторінки
- `<body>`
  - `#home` (Hero) → верхня навігація, заголовок і CTA
  - `#features` → вступ + список Features (3 пункти)
  - `#video` → media preview у вигляді `<video>` всередині `figure`
  - `#futered-block` → окремий promo block “Fastest way to organize”
  - `#newsletter` → Newsletter форма
  - `#partners` → список Partners/логотипів
  - `#testimonials` → заголовок, логотип компанії, картка користувача і CTA
  - `#pricing` → три Pricing плани
  - `#contact` → Contact форма + контакти (список) + карта‑зображення + соцмережі
  - `<footer>` → Footer‑навігація та копірайт

Кожна секція має власний `id` для внутрішньої навігації з меню шапки та футера.

### Оперні точки та структурні елементи
- `nav`: верхня навігація в межах Hero
- `section` (із `id`): логічні блоки контенту
- `h1`–`h3`: ієрархія заголовків
- `footer`: нижня частина сайту
- `figure` + `video` + `source` + `figcaption`: media preview (продуктове відео)
- Інші елементи: `a`, `div`, `p`, `ul`, `li`, `img`, `form`, `label`, `input`, `button`, `strong`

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

### Деталі блоків
- `header > nav`:
  - Назва бренду і головне меню (`Home`, `Product`, `Pricing`, `About`, `Contact`)
  - Додатковий список соцмереж
- `#home` (Hero):
  - Верхня навігація (меню + соціальні лінки), головний заголовок (`h1`) і `CTA` (“Try For Free”)
- `#features`:
  - Заголовок секції (`h2`) і вступний абзац
  - Список Features (3 пункти): OpenType features, Design with real data, Fastest way to take action
- `#video`:
  - `figure` з `<video controls poster>` і одним або кількома `<source>`; можна додати `figcaption`
- `#newsletter`:
  - Зображення‑ілюстрація, підзаголовок/заголовок і Newsletter‑форма (email + кнопка)
- `#partners`:
  - Заголовок, вступ і список Partners (можна замінити на логотипи)
- `#testimonials`:
  - Заголовок, логотип компанії, картка користувача (аватар + підпис) і “More Testimonials”
- `#pricing`:
  - Заголовок, вступ і три плани: FREE, STANDARD, BUSINESS
  - Кожен план містить опис, price text, список можливостей (`ul`) і кнопку замовлення
- `#contact`:
  - Ліворуч: форма (ім’я, email, повідомлення)
  - Праворуч: контакти (списком), карта як зображення та соцмережі
- `footer`:
  - Три колонки навігації (Pages, Trending, Social) і копірайт

### Перелік тегів (за категоріями)
- Документ: `html`, `head`, `meta`, `title`, `body`
- Оперні точки: `nav`, `section`, `footer`
- Заголовки/текст: `h1`, `h2`, `h3`, `p`, `strong`, `cite` (за потреби для цитат)
- Групування: `ul`, `li`, `div`
- Медіа: `figure`, `img`, `video`, `source`, `figcaption`
- Форми: `form`, `label`, `input`, `textarea`, `button`
- Контакти/посилання: `address`, `a` (`mailto:`, `tel:`, внутрішні якорі)

### Як адаптувати/розширити
- Замініть плейсхолдери зображень (`src=""` або тимчасові URL) на реальні
- Додайте CSS для макета і стилів (flex/grid, типографіка, кнопки)
- Додайте JS для інтерактивності (бургер‑меню, обробка форм, плавний скрол)
- Замість назв партнерів використайте SVG‑логотипи; для відгуків можна знову додати `blockquote/cite`

Цей файл документує структуру та семантику, щоби ви могли стилізувати й розвивати сторінку, не порушуючи змістовну організацію HTML.


