# AI OCR · Створення ордера з документа — аналіз флоу (v2)

Основа: референсний флоу на інтерфейсі TMS 2.0 (8 скрінів, 09.12.2026). Він замінює концепт із Figma ([AI Order Intake · Happy path 1](https://www.figma.com/design/3nOGtZW0qlQshT1SqpwISe/AI-OCR-•-Ideation?node-id=1-6895)) там, де вони розходяться.

**Принцип:** AI заповнює форму, а збереження відбувається тільки після того, як диспетчер її перевірив і натиснув Create order. Ручний флоу не змінюється.

## Що змінилося порівняно з концептом у Figma
| Було в концепті | Тепер |
|---|---|
| Floating footer-навігатор «1 of 3» з ↑/↓ | **Немає.** Замість нього статус-банер над формою і бейдж «n of N» на самому полі |
| 5 станів поля (extracted / low confidence / conflict / missing / new) | **2 стани:** заповнене AI (виглядає як звичайне заповнене поле) або **червоне**: значення не знайдено або його треба виправити, і користувач заповнює його вручну |
| Поповер вибору між конфліктними значеннями | Немає. Поле редагується штатним контролом форми (наприклад, address search) |
| Success-тост на формі + віджет «How well did the AI read…» | Немає. Після створення відкривається список Orders: новий рядок підсвічений, success-тост унизу праворуч |
| Формати PDF, JPG, PNG, HEIC, EML, MSG · 20 MB | PDF, JPG, PNG, email (.eml) · **max. 10 MB** |
| Прогрес «elapsed / left» | Тільки «N s elapsed» |

## Флоу по екранах

### 1. New order: точка входу
- **Тулбар** над карткою форми: outline-кнопка **Create from document** (іконка upload, синій текст) і дропдаун **Templates**.
- **Інфо-банер** (лавандовий фон, синя рамка), прибирається через ×:
  - Заголовок: «Got this order as a PDF, photo or email?»
  - Текст: «Upload the document and the AI will prefill the order for you. You can change every field before saving.»
  - Кнопки: tonal-кнопка **Create from document** і текстова **Fill in manually** (закриває банер, лишається порожня форма).
- Нижче існуюча форма без змін. Обидві кнопки Create from document відкривають модалку.

### 2. Модалка «Create order from document»: порожній стан
- Плитка з іконкою upload, заголовок, ×.
- Опис: «Upload a transport order (PDF, photo or email). The AI extracts customer, stops, dates and freight – you review and confirm.»
- Пунктирна dropzone: іконка, кнопка **Click to upload**, «or drag a transport order here», «PDF, JPG, PNG, email (.eml) · max. 10 MB».
- Інфо-рядок (i): «Nothing is saved until you create the order. The document is then attached to it.»
- Кнопки: **Cancel** (secondary) і **Extract order data** (primary, **disabled**, поки файл не обрано).

### 3. Модалка: файл обрано
- Під dropzone (вона стає приглушеною) зʼявляється зелений рядок файлу: ✓, «54_EN_ftl.pdf», «43 KB · ready», кнопка видалення (корзина).
- **Extract order data** стає активною (primary blue).

### 4. Extracting order data
- Модалка закривається. Уся контентна область сторінки (тулбар і картки форми) замінюється екраном прогресу. Хедер і breadcrumb («Control Room › Orders › New») лишаються.
- Іконка документа, «Extracting order data», «54_EN_ftl.pdf · 43 KB».
- Прогрес-бар і «5 s elapsed».
- Чекліст із 5 кроків, у кожного 3 стани:
  - done: зелений чекбокс ✓ і підпис з результатом («1 page read»);
  - active: синій бейдж з номером і «Running …»;
  - pending: сірий номер і сірий текст.
  - Кроки: Reading the document → Recognising order details → Detecting stops, dates & times → Detecting tasks → Matching customers & addresses.
- Внизу: «Nothing is saved until you review it. You can change every field.» і текстова кнопка **Cancel & fill in manually** (повертає порожню форму).
- Після завершення автоматично відкривається заповнена форма.

### 5. Заповнена форма: є поля, які треба перевірити
- **Тулбар:** кнопка Create from document замінюється на **Source document** (іконка файлу) і відкриває завантажений документ. Templates лишається.
- **Warning-банер** (бурштиновий фон і рамка, без ×):
  - «**1 field needs your attention**» (кількість динамічна)
  - «The data from the document has been filled in. Review the highlighted fields before you create the order.»
  - Під текстом може бути **маркований список AI-нотаток про зіставлення з master data** (той самий бурштиновий текст), наприклад:
    - «Customer 'Baltijos Prekės UAB' matched with ID 91.»
    - «Delivery city 'Ljubljana' added as a new delivery party since no matching company was found in the master data.»
- **Форма заповнена** штатними значеннями: Customer («Baltijos Prekės UAB (TB-10085)»), Freight payer, Customer reference, Order type («Full truckload (FTL)»), стопи (Tasks-чипи **Load** синій / **Unload** помаранчевий, Company, Address, Date, Time window, Load ↑/↓ kg), Total, Remarks, Dispatch → Start (обчислюється з першого завантаження). Окремої позначки «заповнено AI» на полях немає.
- **Проблемне поле:** placeholder червоним («Enter address …»), рамка-обводка комірки і синій бейдж-тег **«1 of 1»** над правим верхнім кутом. Бейдж показує номер поля серед проблемних.
- Необовʼязкові незаповнені поля (наприклад, Company у стопі 2) **не** підсвічуються.

### 5b. Панель Source document
- Відкривається кнопкою **Source document** у тулбарі. Поки панель відкрита, кнопка в selected-стані (синя обводка).
- **Права колонка** (~460 px) поруч із формою. Хедер сторінки лишається на всю ширину. Форма, банер і тулбар стискаються, картки Requirements і Dispatch лишаються двома колонками, таблиця стопів отримує горизонтальний скрол.
- Хедер панелі: «Source document», під ним назва файлу («54_EN_ftl.pdf»), × закриває панель.
- **Сегментований перемикач** із двох вкладок. Активна вкладка має світло-синю заливку і синій текст, неактивна — білий фон з обводкою.
  - **Original:** вбудований PDF-переглядач (темний тулбар з іконками annotate, download, print і ⋮; сторінка документа).
  - **Recognised text:** розпізнаний текст документа в картці з обводкою. Значення, які AI переніс у форму, підсвічені **зеленим** (12.12.2026, 08:00-12:00, Steel profiles, 1 pal., 2800 kg тощо). Під карткою легенда з двох чипів: **Please check** (червона обводка, рожевий фон) і **Extracted** (зелений фон).
  - Значення, яке не вдалося перенести (тут «Ljubljana» для адреси доставки), не підсвічене зеленим. «Please check» позначає значення, які треба перевірити.
- Панель не блокує форму: користувач редагує поля, поки документ відкритий.

### 6. Виправлення поля
- Клік по червоній комірці відкриває **штатний контрол** форми. Для адреси це address search: поле пошуку з лупою і список результатів (іконка будівлі, адреса, назва компанії праворуч).
- Рядок стопу можна розгорнути (>), там видно таблицю tasks, яку теж заповнив AI: Task, Load carrier (Euro pallet), Goods / activity (Steel profiles), Dimensions, Quantity, Weight kg, m³, LDM, From / to, ADR, UN no., Total unloaded, + Task.
- Поки поле не заповнене, банер лишається бурштиновим.

### 7. Усі поля перевірено
- Банер змінюється на **success** (зелений фон і рамка):
  - «**All fields reviewed – ready to create the order**»
  - «You corrected 1 value.» (лічильник виправлень)
- Червоний стан і бейдж «1 of 1» зникають, комірка показує вибране значення.
- (Кнопку Create order на скрінах не видно, вона внизу форми. Логічно, що вона активна тільки в цьому стані; треба підтвердити.)

### 8. Ордер створено
- Редирект на **Orders → All orders**.
- Новий ордер (AU-2026-00160) першим рядком, **підсвічений зеленим**, статус **Undispatched**.
- **Success-тост** унизу праворуч: ✓ «Order AU-2026-00160 was created successfully.» і ×.

## Компоненти для інтеграції в існуючу форму
1. Кнопка **Create from document** у тулбарі, після екстракції вона стає **Source document**.
2. **Інфо-банер** (entry point) з tonal-кнопкою, текстовою кнопкою і ×.
3. **Модалка завантаження**: dropzone; стани empty / file ready; disabled / enabled primary.
4. **Екран екстракції** в межах контентної області: прогрес-бар і чекліст кроків (done / active / pending).
5. **Статус-банер** над формою: warning («N fields need your attention» і список нотаток про master data) → success («All fields reviewed»).
5a. **Панель Source document**: права колонка, вкладки Original (PDF-переглядач) / Recognised text (підсвітка Extracted / Please check).
6. **Error-стан поля**: червоний placeholder, обводка і бейдж «n of N».
7. **Success-тост** і підсвічений рядок у списку Orders.

## Рішення для прототипу на DKV Cockpit (09.12.2026)
- AI-компоненти (банери, модалка, екстракція, бейдж, панель Source document, тост) — **як на референсних скрінах TMS 2.0**. Shell і форма — поточний DKV Cockpit.
- Червоне обовʼязкове поле — як у поточному продукті: червона рамка, червоний жирний лейбл, «This is a mandatory field.» під полем + синій бейдж «n of N».
- Обовʼязкові для AI-перевірки: Customer, Freight payer, Stop type, Plan date, Plan time, Stop address search, Truck type. Tasks заповнюються AI.
- «Create from document» і «Extract order data» — помаранчевий акцент продукту (пробуємо). «Save order» = «Create order».
- Requirements AI може відмічати, без акценту.
- Документ доступний **лише через кнопку Source document**, у вкладку Documents не додається.
- Тестовий документ: 54_EN_ftl.pdf (Baltijos Prekės UAB, DE-2612-3054, Praha → Ljubljana, 12.12.2026).

## Відкриті питання
- **Кілька проблемних полів:** як переходити між ними (клік по банеру, Tab, скрол до наступного)? Бейджі «1 of 3», «2 of 3» є, а навігатора немає.
- **Create order:** disabled, поки є червоні поля, чи активна з валідацією при натисканні?
- ~~Source document: як відкривається?~~ Закрито: права панель з вкладками Original / Recognised text (див. 5b).
- Чи підсвічується в Recognised text значення, повʼязане з червоним полем (Please check), і чи є перехід поле ↔ текст по кліку?
- Чи відкривається панель Source document автоматично після екстракції, чи тільки по кнопці?
- **Помилка екстракції** («couldn't read», невірний формат, файл > 10 MB): стани не показані.
- **Cancel / × у модалці і повторне завантаження:** що відбувається з уже заповненими даними?
- Чи лишається банер-точка входу після ×, або закривається назавжди для користувача?
