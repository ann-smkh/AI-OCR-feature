# Існуючий UI — DKV Cockpit · Order management (скріни 09.12.2026)

## Shell
- Сайдбар: лого DKV + «Cockpit»; селектор компанії «TRANS LOGRONO SA / 0000133337» ⌄; пункти з іконками: Cards and prices ⌄, Toll ⌄, E-Mobility ⌄, Vehicle services, Invoices, Analytics ⌄, **Transport management** ⌃ (розгорнутий, біла картка) → Order management (active, сірий фон), Planning view, Track & Trace, Freight exchange, Resource planner, Invoices, Documents, Transport participants, Configuration. Внизу: Start Tour, Data Privacy, Imprint.
- Хедер-картка: заголовок «Order management»; праворуч дзвіночок (бейдж 99+, лавандовий), «?», аватар «TU» + «Tms-Admin User» ⌄.
- Фон сторінки: світлий градієнт (блакитно-персиковий); білі картки з великим радіусом.

## Orders overview
- Кнопка **+ Create new order** (outline помаранчевий, pill) праворуч угорі картки.
- Вкладки статусів: All (324 ⚠), ● Undispatched (170 ⚠, червоний), ● Dispatched (130 ⚠, сірий), ● In progress (24 ⚠, синій), ● Invoicing (помаранчевий), ● Completed (зелений), Cancelled. Активна — синя, підкреслення-таб.
- Тулбар: Filter (pill), Search (underline input з × і лупою), дата-рейндж «01/06/2026 - 30/11/2026» (pill з календарем), праворуч «driver» (налаштування колонок).
- Таблиця: чекбокс, ID ⇅, Status ⇅ (крапка + текст), Company / Origin address ⇅, Driver ⇅, ⋮.
- Пагінація: «Rows 1-30 of 511», сторінки (активна — синій квадрат), Go to page, Rows per page 30.
- Футер: «511 orders», disabled split-кнопка «Generate draft for customer invoice», «Export all».

## New order (форма)
- Картка: «← Back to Orders» (pill), заголовок **New order** (великий, light), праворуч **Route optimization** (pill outline з іконкою), «Status: ● Undispatched», ⋮.
- Вкладки: **Stops** (active, синій, жирне підкреслення) · Financial indicators · Documents.
- Контент Stops (сірий фон):
  - Рядок: **Customer** (select з пошуком, список «[id] Name, City», кнопка «+ Add new» внизу), **Freight payer** (select), **Customer reference (optional)** (input). Окремим рядком праворуч **Template** (select).
  - **Картка стопу**: ліворуч стрілки ↑/↓ (кругла кнопка) для перестановки; хедер: синій круг з номером, «Stop information», праворуч «🗑 Remove stop» (disabled коли 2 стопи, синій — коли можна).
    - Поля: **Stop type** (select: Loading / Unloading / Unloading/Loading / POI), **Company (optional)** (select), **Plan date** (input з календарем, helper «DD/MM/YYYY»; date picker: місяць, Mo–Su, сьогодні — темно-синій круг), **Plan time** (годинник, «00:00 - 00:00», helper «24 hour clock format»).
    - **Reference (optional)**, **Stop address search** (лупа + «Search address» ⌄).
    - **Note (optional)** — textarea з лічильником «0 / 255».
    - **+ Add requirements** (pill) → модалка «Add requirements»: 2 колонки чекбоксів (German-speaking drivers, Loading and unloading by driver, Loading and unloading with lifting platform, Rear loading and unloading, Side loading and unloading, Telephone booking necessary, Time slot booking necessary, 3.5 tons truck only…), Cancel / **Save** (помаранчева заливка).
    - **Tasks** (сіра панель, горизонтальний скрол): рядок «Loading #1»: Packaging & transport goods (select з пошуком + «Add new»), Dimensions per unit L/W/H (mm), Quantity (units, з ×), Weight (kg), Cubical meters (m³), Loading meters (m). «⊕ Add a task» (синій текст). «Total stop load: 1 units · 0 kg · 0,00 m³ · 0,00 m» (для unloading — «Total stop unload»).
  - **+ Add a stop** (pill outline помаранчевий; hover — помаранчева заливка).
  - **Dispatching information** (картка): toggle «Select from third-party fleet»; Truck type (multi-select з чекбоксами: Trailer truck, Rigid truck, Swap body truck, Truck <= 12 t…), Body type (optional, multi-select), Specifications (optional, multi-select); Truck, Trailer (optional), Driver, Co-driver (optional) — select з пошуком, «Not selected», підрядок «ⓘ Cargo space info not available» червоним; чекбокси Trailer required, Driver required, Driver approval required, Co-driver required; disabled «Truck radius search».
- **Липкий футер**: Cancel (pill outline) · **Save order** (pill, disabled — сірий текст).

## Стиль контролів
- Outlined-поля: 1px сіра рамка, лейбл-легенда в розриві рамки зверху-зліва (жирний, темний), значення 18px; focus/open — синя рамка; select — шеврон ⌄/⌃.
- Dropdown: біла панель, поле Search з лупою, рядки з роздільниками, вибраний — світло-синій фон + синій текст.
- Primary-акцент: помаранчевий (DKV) для створення/збереження; синій для активних станів, лінків, чекбоксів.
