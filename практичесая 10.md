# Практическая работа №10 — Flutter: структура и конфигурация проекта

**Дисциплина:** Разработка мобильных приложений  
**Тема:** Анатомия и архитектура проекта во Flutter  
**Цель:** научиться настраивать ресурсы и зависимости, проектировать Feature-first/Clean Architecture, конфигурировать Android/iOS, анализатор, тесты и сборочные окружения.

## Содержание

- [Блок 1. Ресурсы и pubspec.yaml (1–10)](#блок-1-ресурсы-и-pubspecyaml-1–10)
- [Блок 2. Feature-first и Clean Architecture (11–20)](#блок-2-feature-first-и-clean-architecture-11–20)
- [Блок 3. Android/iOS (21–30)](#блок-3-androidios-21–30)
- [Блок 4. Линтинг и статический анализ (31–40)](#блок-4-линтинг-и-статический-анализ-31–40)
- [Блок 5. Flavors, CI/CD и монорепозитории (41–50)](#блок-5-flavors-cicd-и-монорепозитории-41–50)
- [Проверка проекта](#проверка-проекта)

---

## Блок 1. Ресурсы и pubspec.yaml (1–10)

### Задание 1. Каталог масштабируемых изображений (Density-aware)

**Решение:** зарегистрировать только базовый файл; Flutter автоматически выбирает варианты плотности из каталогов `2.0x` и `3.0x`.

`pubspec.yaml`:
```yaml
flutter:
  uses-material-design: true
  assets:
    - assets/images/logo.png
```

Структура:
```text
assets/images/logo.png
assets/images/2.0x/logo.png
assets/images/3.0x/logo.png
```

Использование:
```dart
Image.asset('assets/images/logo.png', width: 120, height: 120)
```

**Проверка:** запустить приложение на эмуляторах с разным devicePixelRatio и убедиться, что логотип отображается без размытия.

### Задание 2. Шрифты normal и italic для светлой и тёмной темы

`pubspec.yaml`:
```yaml
flutter:
  fonts:
    - family: Montserrat
      fonts:
        - asset: assets/fonts/Montserrat-Regular.ttf
          weight: 400
        - asset: assets/fonts/Montserrat-Italic.ttf
          style: italic
          weight: 400
```

`lib/main.dart`:
```dart
MaterialApp(
  theme: ThemeData(fontFamily: 'Montserrat', brightness: Brightness.light),
  darkTheme: ThemeData(fontFamily: 'Montserrat', brightness: Brightness.dark),
  themeMode: ThemeMode.system,
  home: const Scaffold(
    body: Column(
      children: [
        Text('Обычный текст'),
        Text('Курсивный текст', style: TextStyle(fontStyle: FontStyle.italic)),
      ],
    ),
  ),
)
```

### Задание 3. Локальный пакет шрифта

В корневом `pubspec.yaml`:
```yaml
dependencies:
  flutter:
    sdk: flutter
  typography_kit:
    path: packages/typography_kit
```

`packages/typography_kit/pubspec.yaml`:
```yaml
name: typography_kit
publish_to: none
version: 1.0.0
environment:
  sdk: '>=3.3.0 <4.0.0'
dependencies:
  flutter:
    sdk: flutter
flutter:
  fonts:
    - family: Montserrat
      fonts:
        - asset: assets/Montserrat-Regular.ttf
          weight: 400
```

`packages/typography_kit/lib/typography_kit.dart`:
```dart
import 'package:flutter/widgets.dart';

class TypographyKit {
  TypographyKit._();
  static const family = 'Montserrat';
  static TextStyle body(BuildContext context) =>
      Theme.of(context).textTheme.bodyLarge!.copyWith(fontFamily: family);
}
```

### Задание 4. Подключение MP4-видео

`pubspec.yaml`:
```yaml
dependencies:
  flutter:
    sdk: flutter
  video_player: ^2.8.0
flutter:
  assets:
    - assets/video/auth_bg.mp4
```

`lib/features/auth/presentation/auth_video.dart`:
```dart
import 'package:flutter/material.dart';
import 'package:video_player/video_player.dart';

class AuthVideo extends StatefulWidget {
  const AuthVideo({super.key});
  @override
  State<AuthVideo> createState() => _AuthVideoState();
}

class _AuthVideoState extends State<AuthVideo> {
  late final VideoPlayerController controller;

  @override
  void initState() {
    super.initState();
    controller = VideoPlayerController.asset('assets/video/auth_bg.mp4')
      ..setLooping(true)
      ..initialize().then((_) {
        if (mounted) setState(() {});
        controller.play();
      });
  }

  @override
  void dispose() {
    controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) => controller.value.isInitialized
      ? AspectRatio(
          aspectRatio: controller.value.aspectRatio,
          child: VideoPlayer(controller),
        )
      : const Center(child: CircularProgressIndicator());
}
```

### Задание 5. Папка звуковых эффектов

`pubspec.yaml`:
```yaml
dependencies:
  audioplayers: ^5.2.1
flutter:
  assets:
    - assets/audio/
```

`lib/core/sfx.dart`:
```dart
import 'package:audioplayers/audioplayers.dart';

class Sfx {
  Sfx._();
  static final AudioPlayer _player = AudioPlayer();

  static Future<void> tap() =>
      _player.play(AssetSource('audio/tap.mp3'));
}
```

Файлы: `assets/audio/tap.mp3`, `assets/audio/select.mp3`. В `AssetSource` путь указывается без префикса `assets/`.

### Задание 6. Удаление неиспользуемых зависимостей

Сначала проверить импорты в `lib/` и `test/`, затем выполнить:
```bash
dart pub deps
flutter pub deps
flutter pub get
```

Удалить из `dependencies` только пакет, который не импортируется и не нужен другим частям проекта. Пример итогового минимального раздела:
```yaml
dependencies:
  flutter:
    sdk: flutter
  dio: ^5.4.1
```

**Важно:** транзитивный пакет нельзя удалять вручную из `pubspec.lock`; lock-файл обновляет Pub.

### Задание 7. Переопределение транзитивной зависимости

`pubspec.yaml`:
```yaml
dependencies:
  flutter:
    sdk: flutter
  crypto: ^3.0.0

dependency_overrides:
  # Пример переопределения транзитивного http_parser,
  # который используется сетевым стеком Dio.
  http_parser: 4.1.0
```

Проверка:
```bash
flutter pub get
flutter pub deps
```

**Примечание:** пример применим только если выбранная версия совместима с ограничениями пакетов в текущем графе зависимостей. Перед фиксацией сверить фактическое дерево через `flutter pub deps`; override — временная мера, а не способ скрыть конфликт.

### Задание 8. SVG-ассеты

`pubspec.yaml`:
```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_svg: ^2.0.10
flutter:
  assets:
    - assets/icons/
```

`lib/main.dart`:
```dart
import 'package:flutter/material.dart';
import 'package:flutter_svg/flutter_svg.dart';

class SvgLogo extends StatelessWidget {
  const SvgLogo({super.key});
  @override
  Widget build(BuildContext context) =>
      SvgPicture.asset('assets/icons/logo.svg', width: 96, height: 96);
}
```

### Задание 9. Чтение JSON через rootBundle с обработкой ошибок

`pubspec.yaml`:
```yaml
flutter:
  assets:
    - assets/mock.json
```

`lib/core/mock_loader.dart`:
```dart
import 'dart:convert';
import 'package:flutter/services.dart';

class MockLoader {
  static Future<Map<String, dynamic>> load() async {
    final raw = await rootBundle.loadString('assets/mock.json');
    final decoded = jsonDecode(raw);
    if (decoded is! Map<String, dynamic>) {
      throw const FormatException('Ожидался JSON-объект');
    }
    return decoded;
  }
}
```

Пример `assets/mock.json`:
```json
{"name":"catalog","count":42}
```

В интерфейсе вызов оборачивается в `try/catch`; для ошибок чтения показывается отдельное сообщение, а не пустой экран.

### Задание 10. versionCode для RuStore и Google Play

`pubspec.yaml` задаёт отображаемую версию:
```yaml
version: 2.4.1+35
```

В `android/app/build.gradle` (Groovy):
```gradle
def buildVersionCode() {
    def ciNumber = System.getenv("BUILD_NUMBER")
    if (ciNumber != null && ciNumber.isInteger()) {
        return ciNumber.toInteger()
    }
    return (System.currentTimeMillis() / 1000L).toInteger()
}

android {
    defaultConfig {
        versionName "2.4.1"
        versionCode buildVersionCode()
    }
}
```

**Важно:** versionCode должен быть положительным, укладываться в лимит магазина и увеличиваться для каждой публикации. В CI лучше передавать уникальный возрастающий `BUILD_NUMBER`; timestamp — запасной вариант с секундной точностью.

---

## Блок 2. Feature-first и Clean Architecture (11–20)

### Задание 11. Структура фичи cart

```text
lib/features/cart/
  data/
  domain/
  presentation/
```

Создание каталогов:
```bash
mkdir -p lib/features/cart/{data,domain,presentation}
```

### Задание 12. Слой Data

```text
lib/features/cart/data/
  datasources/cart_remote_datasource.dart
  datasources/cart_local_datasource.dart
  models/cart_item_dto.dart
  repositories/cart_repository_impl.dart
```

`cart_item_dto.dart`:
```dart
class CartItemDto {
  const CartItemDto({required this.id, required this.title, required this.price});
  final String id;
  final String title;
  final double price;

  factory CartItemDto.fromJson(Map<String, dynamic> json) => CartItemDto(
    id: json['id'] as String,
    title: json['title'] as String,
    price: (json['price'] as num).toDouble(),
  );
}
```

### Задание 13. Слой Domain

```text
lib/features/cart/domain/
  entities/cart_item.dart
  repositories/cart_repository.dart
  usecases/get_cart.dart
```

`cart_item.dart`:
```dart
class CartItem {
  const CartItem({required this.id, required this.title, required this.price});
  final String id;
  final String title;
  final double price;
}
```

`cart_repository.dart`:
```dart
import '../entities/cart_item.dart';

abstract interface class CartRepository {
  Future<List<CartItem>> getItems();
}
```

### Задание 14. Core Network: клиент, токен и таймауты

`pubspec.yaml`: `dio: ^5.4.1`.

`lib/core/network/api_client.dart`:
```dart
import 'package:dio/dio.dart';

class ApiClient {
  ApiClient({required String baseUrl, required Future<String?> Function() token})
      : dio = Dio(BaseOptions(
          baseUrl: baseUrl,
          connectTimeout: const Duration(seconds: 15),
          receiveTimeout: const Duration(seconds: 15),
        )) {
    dio.interceptors.add(InterceptorsWrapper(
      onRequest: (options, handler) async {
        final value = await token();
        if (value != null && value.isNotEmpty) {
          options.headers['Authorization'] = 'Bearer $value';
        }
        handler.next(options);
      },
    ));
  }

  final Dio dio;
}
```

### Задание 15. Core Storage на flutter_secure_storage

`pubspec.yaml`:
```yaml
dependencies:
  flutter_secure_storage: ^9.2.2
```

`lib/core/storage/secure_storage.dart`:
```dart
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

class SecureStorage {
  SecureStorage({FlutterSecureStorage? storage})
      : _storage = storage ?? const FlutterSecureStorage();
  final FlutterSecureStorage _storage;

  Future<void> saveToken(String token) =>
      _storage.write(key: 'auth_token', value: token);
  Future<String?> readToken() => _storage.read(key: 'auth_token');
  Future<void> deleteToken() => _storage.delete(key: 'auth_token');
}
```

### Задание 16. Core UI / Design System

`lib/core/ui/app_button.dart`:
```dart
import 'package:flutter/material.dart';

class AppButton extends StatelessWidget {
  const AppButton({super.key, required this.label, required this.onPressed});
  final String label;
  final VoidCallback? onPressed;

  @override
  Widget build(BuildContext context) => FilledButton(
    onPressed: onPressed,
    child: Text(label),
  );
}
```

Аналогично общие компоненты размещаются в `core/ui/`: `app_dialog.dart`, `app_text_field.dart`, `app_loading.dart`.

### Задание 17. Локализация l10n

`l10n.yaml`:
```yaml
arb-dir: lib/l10n
template-arb-file: app_en.arb
output-localization-file: app_localizations.dart
```

`lib/l10n/app_en.arb`:
```json
{"@@locale":"en","hello":"Hello"}
```

`lib/l10n/app_ru.arb`:
```json
{"@@locale":"ru","hello":"Привет"}
```

Включить генерацию в `pubspec.yaml`: `flutter: generate: true`. Затем выполнить `flutter gen-l10n`.

### Задание 18. App Router через GoRouter

`pubspec.yaml`: `go_router: ^14.0.0`.

`lib/core/router/app_router.dart`:
```dart
import 'package:go_router/go_router.dart';
import '../../features/cart/presentation/cart_screen.dart';

final appRouter = GoRouter(
  initialLocation: '/',
  routes: [
    GoRoute(
      path: '/',
      builder: (context, state) => const CartScreen(),
    ),
  ],
);
```

В `MaterialApp.router` передать `routerConfig: appRouter`.

### Задание 19. Service Locator / DI через get_it

`pubspec.yaml`: `get_it: ^7.7.0`.

`lib/core/di/injection_container.dart`:
```dart
import 'package:get_it/get_it.dart';

final getIt = GetIt.instance;

Future<void> configureDependencies() async {
  getIt.registerLazySingleton<DateTime Function>(() => DateTime.now);
}
```

Вызвать `await configureDependencies()` до `runApp()` после `WidgetsFlutterBinding.ensureInitialized()`.

### Задание 20. Логгер с уровнями

`lib/core/logger/app_logger.dart`:
```dart
import 'package:flutter/foundation.dart';

enum LogLevel { debug, info, warning, error }

class AppLogger {
  AppLogger._();
  static void log(LogLevel level, String message) {
    if (kDebugMode) debugPrint('[${level.name}] $message');
  }
}
```

Для production не выводить токены, пароли и персональные данные.

---

## Блок 3. Android/iOS (21–30)

### Задание 21. Отображаемое имя приложения

Android, `android/app/src/main/AndroidManifest.xml`:
```xml
<application android:label="My Store" ...>
```

iOS, `ios/Runner/Info.plist`:
```xml
<key>CFBundleDisplayName</key>
<string>My Store</string>
```

### Задание 22. Портретная ориентация

Android, атрибут стартовой Activity:
```xml
<activity
    android:name=".MainActivity"
    android:screenOrientation="portrait"
    android:exported="true">
```

iOS, `Info.plist`: в `UISupportedInterfaceOrientations` оставить `UIInterfaceOrientationPortrait`.

### Задание 23. Разрешение геолокации

Android Manifest:
```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

iOS Info.plist:
```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>Геолокация нужна для показа объектов рядом с вами.</string>
```

Одних записей в конфигурации недостаточно: runtime-разрешение запрашивается у пользователя через подходящий Flutter-плагин.

### Задание 24. Cleartext HTTP только для локальной разработки

`android/app/src/main/res/xml/network_security_config.xml`:
```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="false">10.0.2.2</domain>
    </domain-config>
</network-security-config>
```

В `AndroidManifest.xml` у `application` указать `android:networkSecurityConfig="@xml/network_security_config"`. Для production использовать HTTPS и удалить исключение.

### Задание 25. Native Splash

`pubspec.yaml`:
```yaml
dev_dependencies:
  flutter_native_splash: ^2.4.0

flutter_native_splash:
  color: "#FFFFFF"
  image: assets/images/splash_logo.png
  android: true
  ios: true
```

Генерация:
```bash
dart run flutter_native_splash:create
```

### Задание 26. Deep Links myapp://

Android Manifest внутри Activity:
```xml
<intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="myapp" android:host="open" />
</intent-filter>
```

iOS `Info.plist`: добавить `CFBundleURLTypes` с `CFBundleURLSchemes` → `myapp`. Обработку входящего URI реализовать в приложении.

### Задание 27. Dynamic Colors Android 12+

В нативной теме Android использовать Material 3 DayNight (если проект содержит соответствующую тему):
```xml
<style name="NormalTheme" parent="Theme.Material3.DayNight.NoActionBar">
    <item name="android:windowLightStatusBar">?attr/isLightTheme</item>
</style>
```

Для динамической палитры Flutter-приложения дополнительно использовать поддерживаемую библиотеку/механизм dynamic color и предусмотреть fallback для старых Android.

### Задание 28. Минимальная версия iOS в Podfile

`ios/Podfile`:
```ruby
platform :ios, '13.0'
```

Затем:
```bash
cd ios
pod install
cd ..
```

### Задание 29. ProGuard

`android/app/proguard-rules.pro`:
```pro
# Сохранять аннотации и сигнатуры, нужные reflection-библиотекам.
-keepattributes *Annotation*
-keepattributes Signature
```

Подключить файл в release build type:
```gradle
buildTypes {
    release {
        minifyEnabled true
        shrinkResources true
        proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'),
                      'proguard-rules.pro'
    }
}
```

Правила keep для конкретных библиотек добавлять только по их документации и после проверки релизной сборки.

### Задание 30. Keystore и key.properties

`android/key.properties` (локальный файл, не коммитить):
```properties
storePassword=CHANGE_ME
keyPassword=CHANGE_ME
keyAlias=upload
storeFile=../app/upload-keystore.jks
```

В `.gitignore`:
```gitignore
android/key.properties
android/app/*.jks
```

В начале `android/app/build.gradle`:
```gradle
def keystoreProperties = new Properties()
def keystorePropertiesFile = rootProject.file("key.properties")
if (keystorePropertiesFile.exists()) {
    keystoreProperties.load(new FileInputStream(keystorePropertiesFile))
}
```

Внутри `android { ... }`:
```gradle
signingConfigs {
    release {
        if (keystorePropertiesFile.exists()) {
            keyAlias keystoreProperties["keyAlias"]
            keyPassword keystoreProperties["keyPassword"]
            storeFile file(keystoreProperties["storeFile"])
            storePassword keystoreProperties["storePassword"]
        }
    }
}
buildTypes {
    release {
        signingConfig signingConfigs.release
    }
}
```

Перед релизной сборкой проверить, что файл ключей существует. Реальные пароли и ключи в GitHub не загружать.

---

## Блок 4. Линтинг и статический анализ (31–40)

### Задание 31. Very Good Analysis

`pubspec.yaml`:
```yaml
dev_dependencies:
  very_good_analysis: ^6.0.0
```

`analysis_options.yaml`:
```yaml
include: package:very_good_analysis/analysis_options.yaml
```

### Задание 32. Запрет пустых catch

`analysis_options.yaml`:
```yaml
linter:
  rules:
    - empty_catches
```

Правильная обработка:
```dart
try {
  await repository.load();
} catch (error, stackTrace) {
  AppLogger.log(LogLevel.error, 'Load failed: $error');
  Error.throwWithStackTrace(error, stackTrace);
}
```

### Задание 33. Ограничение длины строк

Включить правило:
```yaml
linter:
  rules:
    - lines_longer_than_80_chars
```

Длинные выражения переносить на несколько строк; комментарии и URL также проверять, а не отключать правило глобально.

### Задание 34. Сортировка импортов

`analysis_options.yaml`:
```yaml
linter:
  rules:
    - directives_ordering
```

Порядок: Dart SDK → Flutter/framework → внешние пакеты → собственные файлы проекта. После изменения выполнить `dart format lib test` и `flutter analyze`.

### Задание 35. BuildContext после await

`analysis_options.yaml`:
```yaml
linter:
  rules:
    - use_build_context_synchronously
```

Безопасный шаблон:
```dart
Future<void> save(BuildContext context) async {
  await repository.save();
  if (!context.mounted) return;
  ScaffoldMessenger.of(context).showSnackBar(
    const SnackBar(content: Text('Сохранено')),
  );
}
```

### Задание 36. Документация публичного API

`analysis_options.yaml`:
```yaml
linter:
  rules:
    - public_member_api_docs
```

`lib/core/formatters/price_formatter.dart`:
```dart
/// Форматирует цену для отображения в интерфейсе.
class PriceFormatter {
  /// Создаёт форматтер цены.
  const PriceFormatter();

  /// Возвращает цену с двумя знаками после запятой.
  String format(double value) => value.toStringAsFixed(2);
}
```

### Задание 37. Имена файлов snake_case

`analysis_options.yaml`:
```yaml
linter:
  rules:
    - file_names
```

Примеры корректных имён: `cart_screen.dart`, `api_client.dart`, `user_profile.dart`. Не использовать пробелы и CamelCase в именах файлов.

### Задание 38. Запрет переназначения параметров

`analysis_options.yaml`:
```yaml
linter:
  rules:
    - parameter_assignments
```

Правило `parameter_assignments` сообщает об изменении значения параметра внутри функции или метода.

```dart
// Плохо: параметр total переназначается.
int addTaxBad(int total) {
  total = total + 20;
  return total;
}

// Хорошо: параметр не меняется, вычисляется новое значение.
int addTax(int total) {
  final result = total + 20;
  return result;
}
```

Не путать с `prefer_final_parameters`: это правило устарело в новых версиях Dart и удаляется из SDK. После включения выполнить `flutter analyze`.

### Задание 39. Контроль освобождения AnimationController

Обычные правила `cancel_subscriptions` и `close_sinks` не проверяют освобождение `AnimationController`. Для отдельной проверки контроллеров можно подключить custom lint.

`pubspec.yaml`:
```yaml
dev_dependencies:
  custom_lint: ^0.7.5
  flutter_custom_lints: ^1.0.19
```

`analysis_options.yaml`:
```yaml
analyzer:
  plugins:
    - custom_lint

custom_lint:
  rules:
    - dispose_controllers
```

`AnimationController` обязательно освобождается в `dispose()`:
```dart
class PulseState extends State<Pulse>
    with SingleTickerProviderStateMixin {
  late final AnimationController controller;

  @override
  void initState() {
    super.initState();
    controller = AnimationController(
      vsync: this,
      duration: const Duration(milliseconds: 700),
    )..repeat(reverse: true);
  }

  @override
  void dispose() {
    controller.dispose();
    super.dispose();
  }
}
```

Проверка: `dart run custom_lint` и `flutter analyze`.

### Задание 40. Локальное подавление lint-предупреждения

```dart
// ignore: avoid_print
print('Временная диагностика');
```

Подавление действует на следующую строку. Использовать только при обоснованном исключении, добавить пояснение и по возможности устранить причину вместо игнорирования.

---

## Блок 5. Flavors, CI/CD и монорепозитории (41–50)

### Задание 41. Android Flavors dev и prod

`android/app/build.gradle`:
```gradle
android {
    flavorDimensions "default"
    productFlavors {
        dev {
            dimension "default"
            applicationIdSuffix ".dev"
            versionNameSuffix "-dev"
        }
        prod {
            dimension "default"
        }
    }
}
```

Запуск: `flutter run --flavor dev` или `flutter run --flavor prod`. Для каждого flavor при необходимости задать отдельные ресурсы и API URL.

### Задание 42. iOS Schemes RunnerDev и RunnerProd

В Xcode: дублировать scheme Runner, назвать копии RunnerDev и RunnerProd; настроить Build Configuration и разные Bundle Identifier, например `ru.example.app.dev` и `ru.example.app`. Проверить Archive для каждой схемы.

### Задание 43. Раздельные иконки Dev и Prod

Вариант через конфигурации генератора:
```yaml
flutter_launcher_icons:
  android: "launcher_icon"
  ios: true
  image_path: assets/icons/prod_icon.png
```

Для dev использовать отдельный файл `assets/icons/dev_icon.png` с заметной надписью DEV и отдельный запуск генератора с dev-конфигурацией. Не заменять production-иконку тестовой при релизе.

### Задание 44. Git pre-commit hook

`.git/hooks/pre-commit` (локально, файл исполняемый):
```bash
#!/usr/bin/env bash
set -euo pipefail
flutter analyze
flutter test
```

Сделать исполняемым: `chmod +x .git/hooks/pre-commit`. Для общего репозитория hook лучше хранить в `scripts/` и подключать через документированную настройку `core.hooksPath`.

### Задание 45. APK и App Bundle

```bash
flutter build apk --release --split-per-abi
flutter build appbundle --release
```

Результаты: `build/app/outputs/flutter-apk/` и `build/app/outputs/bundle/release/app-release.aab`. Релиз подписывать отдельным release-keystore, не debug-ключом.

### Задание 46. GitHub Actions для Flutter

`.github/workflows/flutter.yml`:
```yaml
name: Flutter CI
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          channel: stable
      - run: flutter pub get
      - run: dart format --output=none --set-exit-if-changed .
      - run: flutter analyze
      - run: flutter test
```

### Задание 47. Локальный UI package

`packages/ui_components/pubspec.yaml`:
```yaml
name: ui_components
publish_to: none
version: 1.0.0
environment:
  sdk: '>=3.3.0 <4.0.0'
dependencies:
  flutter:
    sdk: flutter
```

Корневой `pubspec.yaml`:
```yaml
dependencies:
  ui_components:
    path: packages/ui_components
```

Публичные компоненты экспортировать через `packages/ui_components/lib/ui_components.dart`.

### Задание 48. Переменные окружения через flutter_dotenv

`pubspec.yaml`:
```yaml
dependencies:
  flutter_dotenv: ^5.1.0
flutter:
  assets:
    - .env
```

`lib/main.dart`:
```dart
import 'package:flutter/widgets.dart';
import 'package:flutter_dotenv/flutter_dotenv.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await dotenv.load(fileName: '.env');
  runApp(const MyApp());
}
```

**Безопасность:** значения, встроенные в мобильное приложение, можно извлечь. Секретные серверные ключи нельзя хранить в клиентском `.env`; секреты CI хранить в GitHub Actions Secrets.

### Задание 49. Граф зависимостей проекта

Получить список зависимостей:
```bash
flutter pub deps --json > dependencies.json
```

Для визуального графа использовать Mermaid в `docs/dependency-graph.md`:
```mermaid
flowchart TD
  main --> core
  main --> features
  features --> domain
  features --> data
  features --> presentation
  data --> core_network
  presentation --> core_ui
```

Граф отражает направление зависимостей: Domain не должен зависеть от Flutter UI или конкретного HTTP-клиента.

### Задание 50. Итоговый аудит структуры

Рекомендуемая структура:
```text
lib/
  main.dart
  app/
    app.dart
  core/
    di/
    logger/
    network/
    router/
    storage/
    theme/
    ui/
  features/
    auth/
      data/
      domain/
      presentation/
    cart/
      data/
      domain/
      presentation/
```

Проверки:
```bash
flutter pub get
dart format --output=none --set-exit-if-changed .
flutter analyze
flutter test
```

Критерии готовности: `main.dart` только инициализирует приложение; общие сервисы лежат в `core/`; функциональность разделена на `features/`; тесты проходят; нет ошибок анализатора. Для устранения строковых путей к ассетам можно подключить code generation, но перед сдачей проверить совместимость генератора с используемой версией Flutter.

---

## Проверка проекта

Выполнить из корня Flutter-проекта:
```bash
flutter pub get
dart format .
flutter analyze
flutter test
```

Для Android:
```bash
flutter build apk --debug
```
