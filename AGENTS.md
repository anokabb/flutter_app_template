# Flutter / Dart — Project Rules

## Architecture

Use feature-first architecture. Verify actual paths before adding files.

```
lib/
├── main.dart
├── l10n/                         # ARB sources and localization output configured by l10n.yaml
└── src/
    ├── app.dart                  # App widget
    ├── core/
    │   ├── components/           # Shared layouts, forms, pop-ups and controls
    │   ├── constants/            # Environment and storage configuration
    │   ├── extensions/           # Shared Dart and BuildContext extensions
    │   ├── network/
    │   │   ├── client/           # Dio factory and interceptors
    │   │   └── models/           # Shared network errors, including AppError
    │   ├── routing/              # AppRouter and GoRouter configuration
    │   └── services/
    │       ├── locator/          # GetIt registration
    │       └── theme/            # App theme, colors and text styles
    └── features/<feature>/
        ├── data/
        │   ├── models/           # Feature data models
        │   └── repos/            # Repository contracts and implementations
        └── presentation/
            ├── cubit/           # Cubit and state
            └── views/           # Feature screens and widgets, where used
```

Keep request/response handling out of views. A feature owns its data and presentation. Don't import another feature's internal files directly; use an intentional interface or shared core code.

---

## State Management — flutter_bloc Cubits

- Every feature uses a **Cubit** (never BLoC with events).
- State is always a **Freezed union** in a separate `*_state.dart` file, declared as `part of '<cubit>.dart'`.
- The cubit file declares `part '<cubit>.freezed.dart'` and `part '<state>.dart'`.
- States carry data (e.g., `CartState.loaded(CartModel cart)`) — not bare enums.
- Global/singleton cubits are registered as `registerLazySingleton` in `locator.dart`. Scoped/per-screen cubits use `registerFactory`.
- Access singletons via `locator<XCubit>()` inside views/repos, not through `BlocProvider.of`.
- Use `BlocBuilder<XCubit, XState>` with an explicit `bloc: cubit` prop (do not rely on inherited BlocProvider unless the cubit is explicitly provided above).
- Call `emit()` immediately on state change; use `Future.microtask(() => emit(...))` only when you need to emit twice in one frame.

### State pattern

```dart
// *_state.dart
part of 'feature_cubit.dart';

@freezed
class FeatureState with _$FeatureState {
  const factory FeatureState.initial() = FeatureStateInitial;
  const factory FeatureState.loading() = FeatureStateLoading;
  const factory FeatureState.loaded(MyModel data) = FeatureStateLoaded;
  const factory FeatureState.error({required String message}) = FeatureStateError;
}
```

### Cubit pattern

```dart
// feature_cubit.dart
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:freezed_annotation/freezed_annotation.dart';

part 'feature_cubit.freezed.dart';
part 'feature_state.dart';

class FeatureCubit extends Cubit<FeatureState> {
  final FeatureRepository _repository;

  FeatureCubit(this._repository) : super(const FeatureState.initial());

  Future<void> fetchData() async {
    emit(const FeatureState.loading());
    final result = await _repository.getData();
    result.fold(
      (error) => emit(FeatureState.error(message: error.message)),
      (data) => emit(FeatureState.loaded(data)),
    );
  }
}
```

---

## Models — Freezed + json_serializable

Every data model uses `@freezed` + `json_serializable`. Always generate both `.freezed.dart` and `.g.dart`.

```dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'my_model.freezed.dart';
part 'my_model.g.dart';

@freezed
class MyModel with _$MyModel {
  const factory MyModel({
    required int id,
    @JsonKey(name: 'first_name') required String firstName,
    String? optionalField,
  }) = _MyModel;

  // Custom getters require a private constructor:
  const MyModel._();

  factory MyModel.fromJson(Map<String, dynamic> json) => _$MyModelFromJson(json);

  // Static factory for empty/default state:
  factory MyModel.empty() => const MyModel(id: 0, firstName: '');

  // Computed getters go after the private constructor:
  String get displayName => '$firstName';
}
```

Rules:

- All API field name mismatches use `@JsonKey(name: 'snake_case_key')`.
- `dynamic` is acceptable for truly polymorphic API fields.
- Always add `factory MyModel.empty()` for models used as initial cubit state.
- Never write manual `toJson`/`fromJson` — always use code generation.
- Run `fvm dart run build_runner build --delete-conflicting-outputs` after changing models.

---

## Infrastructure / Repositories

Put feature repository contracts and implementations in `data/repos/`. For example, `AuthRepo` exposes typed results and `MockAuthRepo` implements the same contract.

```dart
abstract class FeatureRepository {
  Future<Either<AppError, MyModel>> getData();
}

class DioFeatureRepository implements FeatureRepository {
  DioFeatureRepository(this._dio);
  final Dio _dio;

  @override
  Future<Either<AppError, MyModel>> getData() async {
    try {
      final response = await _dio.get<Map<String, dynamic>>('/endpoint');
      final json = response.data;
      if (json == null) {
        return left(AppError.unknown());
      }
      return right(MyModel.fromJson(json));
    } catch (error) {
      return left(AppError.fromException(error));
    }
  }
}
```

- Return `Future<Either<AppError, T>>` from `fpdart`. `Left(error)` is failure and `Right(data)` is success; the lowercase helpers `left()` and `right()` have the same meaning.
- Parse the response shape defined by the endpoint. The example above assumes a plain JSON object, not a universal `success/data` envelope.
- Translate request and parsing failures at the repository boundary. Use the existing error mapper and logger where applicable; don't log secrets or user payloads.
- Inject the shared client or feature API. Register a repository contract in GetIt when it is shared or needs a selectable implementation, as with `AuthRepo`. Keep feature-local dependencies scoped to the feature.

---

## HTTP Client — Dio

The template registers the shared `Dio` client via `DioFactory` in the GetIt locator. Use the existing feature API wrapper if there is one; otherwise inject the registered client. Do not create another client for each request.

```dart
final dio = locator<Dio>();
final response = await dio.get<Map<String, dynamic>>(
  '/endpoint',
  queryParameters: {'page': 1},
);
```

- Use the configured interceptors for cross-cutting request behavior. Verify that a specific interceptor is installed before assuming auth injection, token refresh, retries or caching.
- Match request bodies and response parsing to the endpoint. Use typed models and `AppError.fromException` or the applicable error variant. Don't expose raw server responses to the UI.
- Use Dio `FormData` and `MultipartFile` when a feature needs multipart uploads.

---

## Dependency Injection — GetIt

```dart
// Registration (locator.dart only)
locator.registerLazySingleton<MyCubit>(() => MyCubit());
locator.registerFactory<MyScreenCubit>(() => MyScreenCubit());

// Access anywhere
locator<MyCubit>().someMethod();
```

- All registrations live in `lib/src/core/services/locator/locator.dart` — never register elsewhere.
- `registerLazySingleton` for cubits/services that outlive a single screen.
- `registerFactory` for cubits that should be fresh per navigation push.
- Follow the authentication lifecycle already implemented in the app. Add a GetIt scope only when a feature genuinely needs one.

---

## Navigation — GoRouter

```dart
// Route constant on the view class itself
class MyView extends StatefulWidget {
  static const routeName = '/my-view';
  // ...
}

// Navigate
context.go(MyView.routeName);
context.push(MyView.routeName);
context.pop();

// With query params
context.push('${MyView.routeName}?id=$id');
// Read:  state.uri.queryParameters['id']

// With extra (typed objects)
context.push(MyView.routeName, extra: myObject);
// Read:  state.extra as MyObject
```

- Every routable screen declares `static const routeName = '/route-name'`.
- Route definitions live in `lib/src/core/routing/app_router.dart` (`AppRouter`) and its route helpers.
- Follow existing navigation nesting and transitions. Use a shell route only when the feature shares a persistent navigation shell.
- Prefer query params for primitives; prefer `extra` for typed objects passed between screens.

---

## Theming & Styling

Access theme via extensions — never call `Theme.of(context)` raw:

```dart
// Colors
context.theme.appColors.primary
context.theme.appColors.secondary
context.theme.appColors.background
context.theme.appColors.onPrimary
context.theme.appColors.borderColor

// Typography — use these, not Theme.of(context).textTheme.*
context.theme.appTextTheme.h1      // 96px bold
context.theme.appTextTheme.h5      // 24px bold
context.theme.appTextTheme.subtitle1  // 16px w800
context.theme.appTextTheme.subtitle2  // 14px w800
context.theme.appTextTheme.subtitle3  // 12px w800
context.theme.appTextTheme.body1   // 16px normal
context.theme.appTextTheme.body2   // 14px normal
context.theme.appTextTheme.body3   // 12px normal

// Override color or weight inline
context.theme.appTextTheme.subtitle2.copyWith(color: Colors.grey)
```

- Use the font configured by the shared theme; do not hardcode a family in feature widgets.
- Never hardcode colors — use `AppColors.*` static constants or `context.theme.appColors.*`.
- Theme extensions (`AppColorsExtension`, `SimpleAppTextThemeExtension`) implement full `copyWith` and `lerp`.

---

## Shared UI Components

Always prefer components from `lib/src/core/components/` over raw Flutter widgets:

| Need                       | Use                                                            |
| -------------------------- | -------------------------------------------------------------- |
| Primary / secondary button | `AppButton(label: '...', onPressed: () {})`                    |
| Text input                 | `AppTextFormField(inputType: InputType.email, label: 'Email')` |
| Bottom sheet / modal       | `CustomPopUpView.show(context: context, view: MyPopUpView())`  |
| App bar                    | `CustomAppBar(title: 'Title')`                                 |
| Screen layout              | `DefaultLayout(title: 'Title', child: ...)`                    |
| Success / error toast      | `showTopAlert('Message', isError: true)`                       |
| Alert dialog               | Use the existing shared dialog or alert component.             |
| Infinite list              | `InfiniteScrollView(...)`                                      |
| Product card               | `ProductCard(...)`                                             |

Pop-up views extend `CustomPopUpView` and `CustomPopUpViewState`:

```dart
class MyPopUpView extends CustomPopUpView {
  const MyPopUpView({super.key});

  @override
  State<MyPopUpView> createState() => _MyPopUpViewState();
}

class _MyPopUpViewState extends CustomPopUpViewState<MyPopUpView> {
  @override
  Widget buildContent(BuildContext context) {
    return Column(children: [...]);
  }
}
```

---

## BuildContext Extensions

```dart
context.localization.someKey   // AppLocalizations — use for all user-facing strings
context.height                 // MediaQuery height
context.width                  // MediaQuery width
context.showSnackBar('msg')    // Bottom snackbar
context.showCustomDatePicker(...)  // Bottom date picker
```

---

## String / Data Extensions

```dart
someString.ucFirst()           // "hello_world" → "Hello world"
someString.formatStatus()      // Capitalises each word
someNullableString.isNullOrEmpty  // true if null, 'null', or blank

someDouble.formatPrice()       // "1,234.56"
someDouble.formatCurrency()    // "1,234.56" (nullable-safe)

someDateTime.formatDate()      // "2024-01-31"
someDateTime.formatNoticeDate()  // "Jan 31st 2024"
someDateTime.formatNotificationDate()  // relative "2h ago" / "Yesterday"
```

---

## Logging

```dart
class MyClass {
  final _log = getLogger('MyClass');  // always name-match the class

  void someMethod() {
    _log.i('Info message');
    _log.w('Warning message');
    _log.e('[ERROR someMethod] ${e.toString()}');
  }
}

// Use the configured HTTP interceptor for diagnostics instead of logging raw payloads.
```

- `getLogger` uses `CustomLogger` which is silenced in release builds automatically.
- Prefix error logs with `[ERROR methodName]` for searchability.
- Never use `print()` — always use `_log` or `dart:developer`'s `log()`.

---

## Local Storage — Hive

Pre-defined boxes (never create new boxes without updating `hive_config.dart`):

```dart
userBox         // encrypted — user data, tokens
cacheBox        // encrypted — HTTP response cache
settingsBox     // encrypted — app settings, biometrics, pin
devBox          // encrypted — environment, expiry override
localizationBox // encrypted — language preference
persistsData    // encrypted — data that survives logout
```

Usage:

```dart
settingsBox.put('key', value);
final value = settingsBox.get('key', defaultValue: fallback);
settingsBox.delete('key');
```

All Hive boxes are AES-encrypted. Key is stored in `FlutterSecureStorage`.

---

## Naming Conventions

| Thing                  | Convention             | Example                           |
| ---------------------- | ---------------------- | --------------------------------- |
| Files                  | `snake_case.dart`      | `cart_repository.dart`            |
| Classes                | `PascalCase`           | `CartRepository`                  |
| Cubits                 | `FeatureCubit`         | `CartCubit`                       |
| States                 | `FeatureState`         | `CartState`                       |
| Repositories           | `FeatureRepository`    | `CartRepository`                  |
| Models                 | `FeatureModel`         | `CartModel`                       |
| Views/screens          | `FeatureView`          | `CartView`                        |
| Widget files           | `feature_widget.dart`  | `cart_icon_widget.dart`           |
| Route names            | `/kebab-case`          | `/cart-view`                      |
| Private methods        | `_camelCase`           | `_buildButton()`                  |
| Constants              | `SCREAMING_SNAKE_CASE` | `API_ROOT`, `ACCOUNT_EXPIRY_TIME` |
| Enum members           | `camelCase`            | `ConfigEnvironments.staging`      |
| Private widget classes | `_PascalCase`          | `_EmptyCart`                      |

---

## Views / Screens

```dart
class MyView extends StatefulWidget {
  static const routeName = '/my-view';
  final String someParam;

  const MyView({super.key, required this.someParam});

  @override
  State<MyView> createState() => _MyViewState();
}

class _MyViewState extends State<MyView> {
  final cubit = locator<MyCubit>();  // get cubit from locator

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: context.theme.appColors.background,
      body: BlocBuilder<MyCubit, MyState>(
        bloc: cubit,
        builder: (context, state) {
          return state.when(
            initial: () => const SizedBox(),
            loading: () => const Center(child: CircularProgressIndicator()),
            loaded: (data) => _buildContent(data),
            error: (msg) => Center(child: Text(msg)),
          );
        },
      ),
    );
  }
}
```

- Prefer `StatefulWidget` for screens that own local UI state.
- Use `StatelessWidget` for pure display widgets with no local state.
- Extract private widget classes (e.g., `class _EmptyCart extends StatelessWidget`) instead of long inline builders.
- Always wrap the root `Scaffold` body with the relevant `BlocBuilder`.
- Avoid `setState` inside `BlocBuilder` — lift local state to fields on the `State` class.

---

## Auth Guard Pattern

- Use the authentication flow and route guards already present in the application. Keep auth decisions in the router or relevant state layer rather than duplicating them in widgets.
- Guard restricted actions. Let guest flows stay accessible where the product allows it. Treat the current user as nullable and handle auth transitions explicitly.

---

## Error Handling

- Repository: turn network or parsing failures into `Left(AppError)`. Return `Right(data)` only after parsing a valid response.
- Cubit: call `result.fold(onError, onSuccess)` with the failure handler first. Emit a user-facing error state or use existing feedback components.
- Show meaningful, localized messages for recoverable failures. Don't show raw exceptions or stack traces to the user.
- Verify the application's current interceptors before assuming automatic token refresh, retries or fallback server messages.

---

## Code Generation

After editing any `@freezed` model or adding `@JsonSerializable`:

```bash
fvm dart run build_runner build --delete-conflicting-outputs
```

After changing assets:

```bash
fvm dart run build_runner build --delete-conflicting-outputs
```

Never manually edit `.freezed.dart` or `.g.dart` files.

---

## Assets

Use generated `Assets` class — never hardcode paths:

```dart
// Images
Assets.images.authBackground2.image(fit: BoxFit.cover)

// SVG
SvgPicture.asset(Assets.svg.store, width: 24)

// GIF
Assets.gif.logoAnimation.image(width: context.width * 0.4)
```

---

## Localization

All user-facing strings go through `AppLocalizations`:

```dart
context.localization.myCart
context.localization.shop
context.localization.yourShoppingCartIsEmpty
```

ARB files are in `lib/l10n/`. `l10n.yaml` sets the source directory and output name `app_localizations.dart`. After editing an ARB file, run `fvm flutter gen-l10n`; don't edit the generated Dart by hand.

Never hardcode English strings in the UI — always add to the ARB file and use `context.localization.*`.

---

## Firebase / Analytics

```dart
final _analyticsService = locator<AnalyticsService>();

_analyticsService.logEvent('Event_Name');
_analyticsService.logLogin(method: 'email');
_analyticsService.logSignUp(email: email);
_analyticsService.logAddToCart(sku: sku, quantity: qty);
_analyticsService.logViewCart(cart: cart);
```

- Use `AnalyticsService` wrapper — never call `FirebaseAnalytics.instance` directly in feature code.
- Follow the checked-in Crashlytics configuration rather than assuming it is active in a given build.

---

## Environment Config

Use `EnvConfig` in `lib/src/core/constants/env_config.dart` for runtime settings. For example, use `EnvConfig.baseUrl` rather than hardcoding an API host. Keep environment values in the configured dotenv files and don't commit credentials or production secrets. Keep test login settings debug-only.

---

## Key Dependencies Reference

| Package                                             | Purpose                                                                  |
| --------------------------------------------------- | ------------------------------------------------------------------------ |
| `flutter_bloc`                                      | Cubit state management                                                   |
| `freezed` + `freezed_annotation`                    | Immutable models and union states                                        |
| `json_serializable` + `json_annotation`             | JSON serialization                                                       |
| `get_it`                                            | Dependency injection                                                     |
| `go_router`                                         | Navigation                                                               |
| `fpdart`                                            | Either type for functional error handling                                |
| `hive_flutter`                                      | Encrypted local storage                                                  |
| `dio`                                               | Shared HTTP client, configured through `DioFactory`                      |
| `google_fonts`                                      | Fonts used by the app theme                                              |
| `flutter_svg`                                       | SVG rendering                                                            |
| `cached_network_image`                              | Network image caching                                                    |
| `flutter_gen`                                       | Type-safe asset access                                                   |
| `logger`                                            | Structured debug logging                                                 |
| `firebase_*`                                        | Analytics, Crashlytics, FCM                                              |
| `connectivity_plus` + `internet_connection_checker` | Network state                                                            |
| `flutter_secure_storage`                            | Hive encryption key storage                                              |
| `tuple`                                             | Tuple2/Tuple3 for multi-return values                                    |
| `fvm`                                               | Flutter version management — prefix all flutter/dart commands with `fvm` |

## Checks before submitting changes

Use the Flutter version pinned in `.fvmrc`. Format touched Dart files, run `fvm flutter analyze`, and run the relevant `fvm flutter test` checks. Add focused tests for changed data mapping, Cubit transitions, or important user-facing behavior. Report checks that couldn't be run.
