# practice-13
### Блок 1: StatelessWidget, декомпозиция и чистый UI (1–10)

## 1. **Визитка специалиста:** Создайте модульный `StatelessWidget` карточки с аватаром, именем, бейджем должности и кнопкой связи.<img width="1864" height="922" alt="image" src="https://github.com/user-attachments/assets/7f8c8217-5d77-45fc-bedb-5f05110af453" />

## 2. **Плитка характеристик товара:** Сверстайте виджет, отображающий иконку параметра, название характеристики и ее значение.<img width="1821" height="918" alt="image" src="https://github.com/user-attachments/assets/0d66f816-c547-4e31-a025-28a9c7258d3e" />

## 3. **Рейтинг звездами:** Напишите виджет, принимающий число `double rating = 4.5` и рисующий 5 звезд (закрашенные, наполовину закрашенные и пустые).<img width="1673" height="907" alt="image" src="https://github.com/user-attachments/assets/edc3d159-7174-4354-bece-a806c0cc47cd" />

## 4. **Бейдж статуса заказа:** Создайте виджет, принимающий перечисление `OrderStatus` и меняющий цвет плашки (зеленый, желтый, красный).<img width="1858" height="941" alt="image" src="https://github.com/user-attachments/assets/0068cade-e189-4a3c-b43b-7c86306949f5" />

## 5. **Индикатор прогресса с процентами:** Сверстайте горизонтальную полосу прогресса с текстовым процентом внутри полосы.<img width="1822" height="916" alt="image" src="https://github.com/user-attachments/assets/8aed670e-f37d-4574-8a6e-7858929680e0" />

## 6. **Цитата с декоративной линией:** Виджет отображения цитаты с цветной вертикальной полосой слева и курсивным текстом.<img width="1920" height="942" alt="image" src="https://github.com/user-attachments/assets/e693311a-5d24-4d34-a913-3cf84a14da80" />

## 7. **Карточка баланса карты:** Сверстайте виджет банковской карты с градиентным фоном и маскированным номером счета. <img width="1920" height="947" alt="image" src="https://github.com/user-attachments/assets/a4f101b7-8991-41c7-8e67-60b1c5adef88" />


## 8. **Элемент списка настроек с переключателем:** Создайте переиспользуемый виджет с иконкой, заголовком и виджетом действия справа.<img width="785" height="358" alt="image" src="https://github.com/user-attachments/assets/20aa131e-f9e5-4801-8ff1-583de7f88594" />


## 9. **Тег категории со счетчиком:** Сверстайте кликабельный овал с названием категории и серым кружком с числом товаров.<img width="1920" height="946" alt="image" src="https://github.com/user-attachments/assets/ebb7a715-c49b-485d-abe1-7d0ece1ef8a1" />


## 10. **Экран пустой выдачи (Empty State):** Сделайте виджет с иллюстрацией, заголовком «Ничего не найдено» и кнопкой сброса фильтра.<img width="784" height="378" alt="image" src="https://github.com/user-attachments/assets/332432ed-b6eb-4e08-afa2-44910286ad60" />


### Блок 2: StatefulWidget и тонкости жизненного цикла (11–20)

## 11. **Интерактивная кнопка-лайк:** Создайте виджет сердечка, меняющий цвет с серого на красный и анимирующий масштаб при клике.<img width="784" height="375" alt="image" src="https://github.com/user-attachments/assets/50c872a6-ed51-4a31-9a51-a6082fcff620" />

## 12. **Секундомер тренировки:** Разработайте экран с кнопками «Старт», «Пауза», «Сброс» с полным контролем таймера в `dispose()`.<img width="779" height="380" alt="image" src="https://github.com/user-attachments/assets/193af722-5d3e-44f3-b152-abbad8dfd0a8" />

## 13. **Аккордеон (Сворачиваемый блок):** Создайте виджет с заголовком, по тапу на который плавно раскрывается блок скрытого текста.<img width="786" height="383" alt="image" src="https://github.com/user-attachments/assets/eecc30b4-2c4a-46b2-9762-6172b4a0e493" />

## 14. **Поле ввода с маской телефона:** Реализуйте форматирование ввода телефонного номера на базе слушателя `TextEditingController`.<img width="1920" height="949" alt="image" src="https://github.com/user-attachments/assets/67ab1539-1d85-4ae3-a764-8af952a984ff" />

## 15. **Детектор сворачивания экрана:** Реализуйте подписку на системный жизненный цикл приложения через миксин `WidgetsBindingObserver`.<img width="1920" height="946" alt="image" src="https://github.com/user-attachments/assets/278f7680-5cbc-4980-834a-5f7fc8f64e56" />

## 16. **Счетчик символов в реальном времени:** Поле ввода отзыва, под которым отображается счетчик оставшихся знаков (например, «Осталось 140 из 200»).<img width="1920" height="950" alt="image" src="https://github.com/user-attachments/assets/17b0b52b-408c-4bab-8b05-4804033bbcda" />

## 17. **Динамический переключатель вкладок (Custom Tab):** Сделайте свой переключатель из 3 кнопок без использования готового `TabBar`.<img width="1918" height="937" alt="image" src="https://github.com/user-attachments/assets/1d870bd5-a7a3-49e2-a04d-1cb82a600ee5" />

## 18. **Интерактивный ползунок громкости:** Создайте виджет со слайдером, меняющим иконку динамика (без звука, тихо, громко) в зависимости от значения.<img width="792" height="381" alt="image" src="https://github.com/user-attachments/assets/e135aa88-cd77-4ad5-9b70-5519e6cff14f" />

## 19. **Переключатель видимости пароля:** Поле ввода пароля с иконкой глаза, переключающей режим скрытия символов `obscureText`.<img width="774" height="366" alt="image" src="https://github.com/user-attachments/assets/06f50a4a-0c58-4e23-9577-d49b6bd03d4a" />

## 20. **Автоматический переход фокуса:** Сверстайте 4 поля для ввода SMS-кода, автоматически переключающие фокус на следующее поле по мере ввода.<img width="1919" height="945" alt="image" src="https://github.com/user-attachments/assets/53ba7cd3-e2ea-4d9d-845b-474735680b6b" />


### Блок 3: BuildContext, темы и Inherited-навигация (21–30)

## 21. **Адаптивный размер шрифта под экран:** Настройте размер текста заголовка как 5% от ширины экрана через `MediaQuery.sizeOf(context).width`.<img width="1920" height="944" alt="image" src="https://github.com/user-attachments/assets/ef2cbb9e-b1d8-4996-bcab-b24b391f11f3" />

## 22. **Кастомный показ диалога подтверждения:** Напишите функцию `Future<bool?> showConfirmDialog(BuildContext context)`, возвращающую выбор пользователя.<img width="790" height="373" alt="image" src="https://github.com/user-attachments/assets/c277caaa-e68e-4f4a-8aeb-9e654928a026" />

## 23. **Кнопка вызова SnackBar с отменой (Undo):** По нажатию на кнопку покажите всплывающее уведомление с кнопкой «Отменить действие».<img width="1920" height="949" alt="image" src="https://github.com/user-attachments/assets/fab1aa38-1be6-43d2-9f54-88214e378561" />

## 24. **Проверка доступности темной темы:** Выведите на экран текст «Активна темная тема» на основе проверки яркости платформы через контекст.<img width="1920" height="950" alt="image" src="https://github.com/user-attachments/assets/20db830f-e2ff-4e8d-a9af-29cad79a913a" />

## 25. **Глубокий поиск формы (FormState):** Создайте вложенный виджет, который находит родительскую форму и вызывает метод сброса `reset()`.<img width="1919" height="947" alt="image" src="https://github.com/user-attachments/assets/8ad2b3be-9335-4fd5-b09a-b8c6988adfbe" />

## 26. **Определение наличия экранного выреза (Notch):** Выведите высоту верхнего отступа статус-бара через `MediaQuery.paddingOf(context).top`.<img width="787" height="381" alt="image" src="https://github.com/user-attachments/assets/83a2e633-43d2-4cf3-9b89-8d19a49e4772" />

## 27. **Программное закрытие клавиатуры:** Реализуйте снятие фокуса с поля ввода по клику на свободную область экрана через `FocusScope.of(context).unfocus()`.<img width="1920" height="948" alt="image" src="https://github.com/user-attachments/assets/806dcbcf-b333-41ef-9310-8f1995db5359" />

## 28. **Чтение аргументов маршрута:** Извлеките переданные параметры экрана через `ModalRoute.of(context)!.settings.arguments`.<img width="1918" height="944" alt="image" src="https://github.com/user-attachments/assets/688db757-d5d7-4b34-9b48-d2c50f7bb3d8" />

## 29. **Динамический диалог выбора цвета:** Откройте диалоговое окно и передайте выбранный цвет обратно на вызывающий экран.<img width="1920" height="945" alt="image" src="https://github.com/user-attachments/assets/51949f04-8f93-4cd4-a456-acb4277d61b9" />

## 30. **Изоляция локальной темы (Theme nesting):** Оберните отдельную карточку в локальный виджет `Theme`, переопределив цвет кнопок только внутри нее.<img width="1920" height="945" alt="image" src="https://github.com/user-attachments/assets/feaf10b0-fe94-47c2-b74d-1bc3c963fb69" />


### Блок 4: Управление состоянием и ключи (Keys) (31–40)

## 31. **Интерактивный список To-Do с перестановкой:** Реализуйте список задач с возможностью перетаскивания строк через `ReorderableListView` и `ValueKey`.<img width="1909" height="941" alt="image" src="https://github.com/user-attachments/assets/051d16c9-5f95-4962-bc35-fa88bbc4c7d9" />

## 32. **Удаление свайпом (Dismissible):** Сделайте удаление элементов карточек свайпом в сторону с обязательным уникальным `Key`.<img width="867" height="421" alt="image" src="https://github.com/user-attachments/assets/b5da004e-ca0d-48c1-b0a8-3c81cfb32fda" />

## 33. **Сброс формы по кнопке:** Используйте `GlobalKey<FormState>` для очистки 5 текстовых полей формы одним кликом.<img width="1917" height="960" alt="image" src="https://github.com/user-attachments/assets/1442e5d4-4279-4174-a7e6-f54c36c59ef6" />

## 34. **Сохранение позиции скролла при переключении табов:** Используйте `PageStorageKey` для сохранения положения списка при переходе между вкладками.<img width="785" height="386" alt="image" src="https://github.com/user-attachments/assets/1abfe279-c479-4c5c-a8da-11ae2aebf381" />

## 35. **Анимация замены одного виджета другим:** Используйте `AnimatedSwitcher` с указанием разных ключей для запуска плавной анимации смены иконки.<img width="1920" height="945" alt="image" src="https://github.com/user-attachments/assets/c530fd3d-aa53-4bd8-b016-054ab4f74252" />

## 36. **Кастомный ObjectKey для сущности базы:** Примените `ObjectKey` для элементов каталога, сравниваемых по набору свойств.<img width="1920" height="937" alt="image" src="https://github.com/user-attachments/assets/07d05a2c-594d-473a-b7b5-c596060abadc" />

## 37. **Очистка стейта дочернего виджета:** Сбросьте состояние калькулятора внутри модального окна через замену `UniqueKey`.<img width="1917" height="936" alt="image" src="https://github.com/user-attachments/assets/d969418b-61fd-4528-88f6-9ee539eb487e" />

## 38. **Поиск размера отрендеренного виджета:** С помощью `GlobalKey` и `currentContext.size` определите реальную высоту карточки в пикселях.<img width="888" height="433" alt="image" src="https://github.com/user-attachments/assets/3c277a20-fe85-4161-8186-e9e79b216b2e" />

## 39. **Предотвращение дублирования ключей:** Смоделируйте ошибку падения Flutter при создании двух одинаковых `GlobalKey` на одном экране и исправьте ее.<img width="1919" height="941" alt="image" src="https://github.com/user-attachments/assets/40d3f1a8-bb36-437d-84d4-37d556da100d" />

## 40. **Перемещение виджета между двумя родителями:** Реализуйте перенос видеоплеера из полноэкранного режима в плавающее окно с сохранением воспроизведения через `GlobalKey`.<img width="772" height="379" alt="image" src="https://github.com/user-attachments/assets/dc37014a-1909-4df4-8247-ffb7b96ab3a6" />


### Блок 5: Сложные каркасы Scaffold и композиция виджетов (41–50)

## 41. **Экран профиля с растягивающейся шапкой:** Сверстайте экран на базе `CustomScrollView` и `SliverAppBar`, плавно сворачивающейся при скролле.<img width="779" height="325" alt="image" src="https://github.com/user-attachments/assets/8d14d2b9-53f4-4954-a318-072ba24206d6" />

## 42. **Плавающая нижняя шторка (Persistent BottomSheet):** Закрепите панель управления аудиоплеером над `BottomNavigationBar`.<img width="1920" height="950" alt="image" src="https://github.com/user-attachments/assets/e3a56068-ab2e-4656-bd30-469efa42277c" />

## 43. **Экран с несколькими плавающими кнопками:** Разместите две кнопки действия `FloatingActionButton` в ряд с аккуратными отступами.<img width="1920" height="946" alt="image" src="https://github.com/user-attachments/assets/bc057197-e613-4bd7-9868-fe402f1d81b1" />

## 44. **Экран настроек с группированными секциями:** Сверстайте экран параметров приложения со скругленными серыми блоками настроек.<img width="1916" height="944" alt="image" src="https://github.com/user-attachments/assets/dada85b3-165b-41b4-af3d-d386ff21031b" />

## 45. **Шапка с кастомной формой выреза:** Сделайте волнообразную нижнюю границу `AppBar` с помощью свойства `shape`.<img width="1920" height="948" alt="image" src="https://github.com/user-attachments/assets/2f16147c-e246-4586-882f-95c389835a9c" />

## 46. **Экран оформления заказа с закрепленным подвалом:** Список покупок прокручивается, а панель с итоговой ценой и кнопкой оплаты намертво зафиксирована внизу.<img width="1920" height="949" alt="image" src="https://github.com/user-attachments/assets/da4774dc-5a8f-4912-ade8-53a4016b88c5" />

## 47. **Полноэкранный загрузочный оверлей:** Наложите полупрозрачный слой с индикатором загрузки поверх всего экрана `Scaffold` при отправке данных.<img width="1918" height="954" alt="image" src="https://github.com/user-attachments/assets/6a744d89-ab63-46f9-8fa5-0578859c7c1a" />

## 48. **Боковое меню с анимацией профиля:** Сделайте кастомный `Drawer`, сворачивающий аватар пользователя в миниатюру при открытии подменю.<img width="1919" height="954" alt="image" src="https://github.com/user-attachments/assets/ad8689b3-5fe5-4c33-854d-056e1328da4f" />

## 49. **Многоуровневый экран с вложенными навигаторами:** Создайте экран с собственной независимой навигацией внутри одной из вкладок `BottomNavigationBar`.<img width="1919" height="946" alt="image" src="https://github.com/user-attachments/assets/e7cf112b-dbd7-4ff4-9762-a403e3255e71" />

## 50. **Итоговый комплексный экран мобильного банка (Production Screen):**
    - `Scaffold` с градиентным `AppBar` и кнопкой уведомлений со счетчиком.
    - Горизонтальная прокрутка пластиковых карт пользователя (`PageView`).
    - Быстрые действия круглыми кнопками (`Row` с равным распределением).
    - Список последних операций со свайпом для повтора платежа (`Dismissible` с `ValueKey`).
    - Полная декомпозиция: ни один отдельный виджет не превышает 50 строк кода.
<img width="1920" height="947" alt="image" src="https://github.com/user-attachments/assets/c126e607-f620-4fca-87b2-416bf1db6c62" />

---
