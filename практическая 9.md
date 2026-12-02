# 50 Смешанных заданий по асинхронной разработке
## Задания охватывают реальные сценарии клиентской мобильной разработки (REST API, WebSocket, фоновые очереди, кэширование, датчики, архитектура MVI/BLoC).

## Блок 1: Сетевые запросы, таймеры и Future
### Имитатор HTTP GET запроса: Напишите функцию fetchData(String url), возвращающую JSON через 1200 мс с обработкой статусов 200, 404 и 500.
<img width="1837" height="741" alt="image" src="https://github.com/user-attachments/assets/5066197f-dbc5-471f-89be-babb27d87075" />

### Экспоненциальная задержка (Exponential Backoff): Реализуйте повтор сетевого запроса с прогрессирующей паузой: 1с, 2с, 4с, 8с при возникновении SocketException.
<img width="1859" height="752" alt="image" src="https://github.com/user-attachments/assets/dd20efc1-b362-4486-8b8f-ff841bcb0342" />

### Параллельная загрузка медиафайлов: Скачайте метаданные для 5 картинок одновременно через Future.wait(), ограничив параллелизм до 2 одновременных вызовов.
<img width="1818" height="735" alt="image" src="https://github.com/user-attachments/assets/1290e1f6-a367-4abe-8720-a2bd96139435" />

### Валидатор доступности сервера (Ping): Отправьте пинг-запросы к трем зеркалам и верните URL первого ответившего сервера (Future.any).
<img width="1843" height="728" alt="image" src="https://github.com/user-attachments/assets/f4a8ab48-0fe5-4ac6-b141-db9477ae16ec" />

### Прерываемый запрос по таймауту: Оберните вызов длительного сохранения профиля в таймаут 3 секунды с аварийным прерыванием операции.
<img width="1856" height="730" alt="image" src="https://github.com/user-attachments/assets/4185af2f-681d-4384-b6da-b8656d3fa1af" />

### Очередь последовательного выполнения (Async Queue): Спроектируйте класс, выполняющий поступающие асинхронные задачи строго по очереди друг за другом (FIFO).
<img width="1845" height="728" alt="image" src="https://github.com/user-attachments/assets/a66581dc-52cd-4720-9ebb-644092e2a36e" />

### Асинхронный замер времени выполнения: Напишите утилиту benchmark(Future Function() task), замеряющую точное время выполнения асинхронного блока в миллисекундах (Stopwatch).
<img width="1852" height="723" alt="image" src="https://github.com/user-attachments/assets/8f5641cb-78aa-4630-9b29-0d7f40194da2" />

### Ленивый асинхронный синглтон: Реализуйте инициализацию конфигурации приложения AppConfig.getInstance(), выполняющую чтение данных из асинхронного источника ровно один раз.
<img width="1844" height="736" alt="image" src="https://github.com/user-attachments/assets/7baf55ab-9cc1-48e7-8b25-5268da8871d8" />

### Параллельное слияние локального и сетевого кэша: Запустите чтение локальной базы SQLite и сетевой вызов одновременно, вернув локальные данные, если сеть не успела ответить за 300 мс.
<img width="1814" height="725" alt="image" src="https://github.com/user-attachments/assets/78f685c5-3209-4b8f-a654-b2ca7704a053" />

### Асинхронный дебаунсер (Debounce): Напишите функцию, откладывающую выполнение сетевого поиска на 400 мс и сбрасывающую таймер при каждом новом нажатии клавиши.
<img width="1833" height="726" alt="image" src="https://github.com/user-attachments/assets/a1f2d568-f747-4f86-832f-19893b637117" />

## Блок 2: Потоковые данные, датчики и Stream API
### Слушатель котировок криптовалют: Смоделируйте WebSocket-поток, передающий случайную цену биткоина раз в 200 мс, и отфильтруйте всплески более 5%.
<img width="1852" height="749" alt="image" src="https://github.com/user-attachments/assets/511659e6-52e1-4d33-b49b-57e7e34d47a4" />

### Стриминг прогресса скачивания файла: Напишите асинхронный генератор async*, передающий процент загрузки от 0% до 100% с шагом в 10% каждые 300 мс.
<img width="1849" height="744" alt="image" src="https://github.com/user-attachments/assets/be792c71-f305-42f2-a2c2-00715674b6c0" />

### Объединение двух потоков (Merge): Создайте функцию, объединяющую события из потока геолокации и потока компаса в единый поток навигации.
<img width="1840" height="733" alt="image" src="https://github.com/user-attachments/assets/a0cfaf3b-cc48-40bd-8a4c-f7cbf5874b88" />

### Дросселирование потока (Throttle): Реализуйте оператор, пропускающий не более одного клика по кнопке в секунду из непрерывного потока нажатий.
<img width="1859" height="734" alt="image" src="https://github.com/user-attachments/assets/c8c1b4a9-2582-4e9a-8c40-f1f65669da12" />

### Поток шагов акселерометра: Сгенерируйте поток показаний ускорения по трем осям, подсчитывающий число шагов при превышении порогового значения.
<img width="1857" height="746" alt="image" src="https://github.com/user-attachments/assets/fc4343af-58aa-4ce5-b411-70c8f184ff97" />

### Автоматическое переподключение потока (Reconnection): Напишите слушатель стрима чата, который при возникновении ошибки автоматически пересоздает подписку через 2 секунды.
<img width="1846" height="816" alt="image" src="https://github.com/user-attachments/assets/4da86841-e1ec-4e74-a03d-50a703098aa6" />

### Буферизация потока пачками (Buffer / Chunk): Накапливайте события кликов в список и отдавайте их пачками по 5 штук или раз в 3 секунды.
<img width="1844" height="725" alt="image" src="https://github.com/user-attachments/assets/d669bc6e-65b6-4726-8d86-c15ca50359ad" />

### Поток обратного отсчета для OTP-кода: Создайте стрим таймера на 60 секунд для экрана ввода SMS с уведомлением о завершении срока жизни кода.
<img width="1841" height="860" alt="image" src="https://github.com/user-attachments/assets/bc571a37-10bd-46d1-9cf4-8fc70ed570b6" />

### Потоковый калькулятор скользящего среднего: Спроектируйте стрим, принимающий числа и отдающий скользящее среднее значение последних 5 измерений.
<img width="1854" height="742" alt="image" src="https://github.com/user-attachments/assets/5711e1e8-8a4f-4af8-8889-a6ba6c441ade" />

### Преобразование Stream в Future: Извлеките последнее значение из конечного потока с помощью метода stream.last.
<img width="1846" height="488" alt="image" src="https://github.com/user-attachments/assets/505af24b-a59a-453e-9c6f-e2c246dfa7f2" />

## Блок 3: Реактивные шины событий и StreamController
### Шина глобальных событий (EventBus): Создайте синглтон EventBus на базе широковещательного StreamController для обмена событиями между несвязанными экранами.
<img width="1863" height="734" alt="image" src="https://github.com/user-attachments/assets/01c52f54-6f22-4b08-a2fd-e358e078576d" />

### Реактивная корзина интернет-магазина: Реализуйте класс CartStore, транслирующий в стрим текущее количество товаров и итоговую сумму при вызовах add() и remove().
<img width="1858" height="740" alt="image" src="https://github.com/user-attachments/assets/6151f64a-4875-42f3-a401-f9a6e4e97eec" />

### Счетчик непрочитанных сообщений: Спроектируйте контроллер бейджа уведомлений, увеличивающий счетчик при новых событиях и сбрасывающий его в ноль при прочтении.
<img width="1851" height="731" alt="image" src="https://github.com/user-attachments/assets/fc875cea-cfe0-4bcb-bd26-1c8865e12863" />

### Управление состоянием аудиоплеера: Реализуйте AudioPlayerBloc со стримом состояний: PlayerStopped, PlayerPlaying(track), PlayerPaused.
<img width="1849" height="735" alt="image" src="https://github.com/user-attachments/assets/5c23f762-585b-4ee4-9473-417006d18531" />

### Контроллер бесконечной ленты (Pagination Stream): Спроектируйте стрим, подгружающий следующую страницу новостей при передаче события LoadNextPage.
<img width="1849" height="742" alt="image" src="https://github.com/user-attachments/assets/49a0cf17-7266-478f-b19c-f4f08b139ba0" />

### Реактивный переключатель темной темы: Создайте менеджер темы приложения, отдающий ThemeMode.dark или ThemeMode.light через BehaviorSubject-подобный контроллер.
<img width="1852" height="734" alt="image" src="https://github.com/user-attachments/assets/eb9b0db3-de54-4698-8fe8-0da338270864" />

### Слушатель сетевого статуса (Connectivity Stream): Контроллер, транслирующий изменения подключения (WiFi, Cellular, None) во все подписанные модули.
<img width="1847" height="734" alt="image" src="https://github.com/user-attachments/assets/34b607f9-42e6-46ea-88e0-a9f329f7245a" />

### Защита контроллера от утечек памяти (Auto-Dispose): Напишите класс с механизмом проверки наличия подписчиков и автоматическим вызовом close() при обнулении слушателей.
<img width="1852" height="723" alt="image" src="https://github.com/user-attachments/assets/91106560-ea06-40e7-8cf2-bb4ca1548a6c" />

### Валидация формы регистрации на стримах: Создайте два потока для полей Email и Пароль, объедините их через Rx.combineLatest-подобную логику и отдавайте флаг активности кнопки isSubmitEnabled.
<img width="1861" height="736" alt="image" src="https://github.com/user-attachments/assets/36f2e07c-84cb-46f7-87ae-3e317c7d7216" />

### Потоковый логгер крашей: Направляйте все неотловленные ошибки приложения через StreamController в фоновый модуль отправки аналитики.
<img width="1853" height="733" alt="image" src="https://github.com/user-attachments/assets/7049679a-0937-403e-9ec6-828cb24ef335" />

## Блок 4: Изоляты и ресурсоемкие параллельные задачи
### Фоновая генерация миниатюр (Thumbnail Generator): Обработайте массив байтов изображения в Isolate.run(), изменив его размер и вернув сжатый массив.
<img width="1836" height="724" alt="image" src="https://github.com/user-attachments/assets/5b0f2953-dc7c-43f5-b0ef-9efcf2c5f55b" />

### Шифрование базы заметок: Выполните шифрование большого текстового файла по алгоритму XOR / AES в параллельном изоляте без просадки FPS.
<img width="1849" height="727" alt="image" src="https://github.com/user-attachments/assets/7726351d-d880-408d-b143-ecf827552d03" />

### Полнотекстовый поиск по 100 000 документов: Передайте поисковый запрос и список документов в фоновый изолят, вернув 10 наиболее релевантных совпадений.
<img width="1847" height="740" alt="image" src="https://github.com/user-attachments/assets/19a1d1dc-d27c-4518-b0c4-e1fbb045b7f5" />

### Парсинг тяжелого GeoJSON карты города: Распарсите координаты полигонов районов города в фоновом потоке памяти и верните готовые структуры данных.
<img width="1846" height="724" alt="image" src="https://github.com/user-attachments/assets/831f95be-ce13-4390-a83e-3553bacaeb84" />

### Сжатие логов в ZIP-архив: Смоделируйте упаковку текстовых журналов в сжатый архив через изолят перед отправкой в техподдержку.
<img width="1846" height="736" alt="image" src="https://github.com/user-attachments/assets/ff22f8eb-ac92-4f61-ae7e-3bfc09aeeb94" />

### Двусторонний пул воркеров (Worker Pool): Создайте менеджер из двух постоянно работающих изолятов, распределяющий между ними математические задачи.
<img width="1847" height="729" alt="image" src="https://github.com/user-attachments/assets/144553bc-92ea-486f-ab68-4a484614d8b4" />

### Генерация PDF-отчета: Сформируйте текстовую структуру финансового отчета за год в параллельном изоляте.
<img width="1847" height="736" alt="image" src="https://github.com/user-attachments/assets/04a32d4d-6172-4709-bad5-43dfde2a8cde" />

### Сортировка массива из 1 000 000 чисел: Сравните время сортировки массива в главном потоке и в отдельном изоляте.
<img width="1858" height="742" alt="image" src="https://github.com/user-attachments/assets/c0ca4681-9789-476b-aaed-661c2902cbf6" />

### Конвертер аудио-семплов: Смоделируйте преобразование массива сырых аудио-семплов в изоляте.
<img width="1849" height="732" alt="image" src="https://github.com/user-attachments/assets/5fb744c9-09fa-4cf0-959f-1684292d6e8f" />

### Безопасная передача больших объектов (TransferableTypedData): Передайте большой бинарный буфер между изолятами без затратного копирования памяти.
<img width="1838" height="727" alt="image" src="https://github.com/user-attachments/assets/d38910b2-1412-4637-9f7b-cddc7ab5be73" />

## Блок 5: Сложные асинхронные архитектуры и отказоустойчивость
### Отмена сетевой операции через CancelToken: Реализуйте класс токена отмены, выбрасывающий CancellationException при прерывании пользователем ухода со страницы.
<img width="1853" height="733" alt="image" src="https://github.com/user-attachments/assets/270f1f28-2ad1-4c5e-a716-63258efb9a55" />

### Репликация базы данных с разрешением конфликтов: Синхронизируйте две асинхронные очереди изменений с временными метками (Timestamps).
<img width="1856" height="735" alt="image" src="https://github.com/user-attachments/assets/70d2489d-07a7-405f-aa9d-32d52f764e17" />

### Асинхронная очередь сохранения офлайн-заказов: Сохраняйте оформленные без интернета заказы в локальную очередь и автоматически отправляйте их по одному при восстановлении сети.
<img width="1855" height="756" alt="image" src="https://github.com/user-attachments/assets/42c4a9cd-1fea-42aa-82a6-502f09722a21" />

### Паттерн Circuit Breaker: Реализуйте защиту от падения сервера: если 5 запросов подряд завершились ошибкой, переведите сервис в режим «Разрыв цепи» на 30 секунд.
<img width="1852" height="738" alt="image" src="https://github.com/user-attachments/assets/e9ac9251-1b9f-4df3-a46f-56409b4689f0" />

### Асинхронный семафор (Rate Limiter): Ограничьте число одновременных сетевых обращений к API до 3 параллельных потоков.
<img width="1854" height="731" alt="image" src="https://github.com/user-attachments/assets/1e848ea8-436c-4902-adde-e7879d1e0afa" />

### Гонка состояний при быстром вводе (Race Condition Fix): Защитите поисковую строку: гарантируйте, что старый медленный ответ сервера не перезапишет новый быстрый ответ.
<img width="1861" height="734" alt="image" src="https://github.com/user-attachments/assets/65c68465-2aeb-4fa8-a6eb-56d5565af11d" />

### Слушатель жизненного цикла приложения: Свяжите события сворачивания приложения с мгновенной приостановкой всех активных StreamSubscription.
<img width="1835" height="731" alt="image" src="https://github.com/user-attachments/assets/3e968fe0-535b-42d6-87c9-bfe8b7fbab3e" />

### Конечный автомат асинхронной синхронизации: Реализуйте переключение стейтов Idle -> Syncing(progress) -> Success -> Error с защитой от повторного запуска во время синхронизации.
<img width="1857" height="730" alt="image" src="https://github.com/user-attachments/assets/f5865260-913d-4039-b185-0387f8a2a01e" />

### Многоуровневый кэш (Memory -> Disk -> Network): Спроектируйте функцию, последовательно проверяющую быструю оперативную память, затем локальный диск и только потом идущую в сеть.
<img width="1845" height="736" alt="image" src="https://github.com/user-attachments/assets/7f946dcb-6bc3-450e-b999-4bd02f419de0" />

### Итоговый реактивный модуль финансового терминала (Production Architecture):
<img width="1843" height="743" alt="image" src="https://github.com/user-attachments/assets/79bfca10-70ad-4685-b874-4047ef33d0d4" />
