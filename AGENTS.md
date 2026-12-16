# Flutter / Dart — Project Rules

Project-specific rules for this template. When a rule and the code disagree, check the code, follow it, and flag the mismatch.

## Architecture

Feature-first. Verify actual paths before adding files.

```
lib/
├── main.dart
├── l10n/                          # ARB sources (see l10n.yaml)
└── src/
    ├── app.dart                   # App widget
    ├── core/
    │   ├── components/            # Shared UI (buttons, forms, pop-ups, dropdowns, pickers, layouts)
    │   ├── constants/             # env_config.dart (EnvConfig), hive_config.dart (boxes)
    │   ├── extensions/            # BuildContext, String, Duration, DateTime, Widget extensions
    │   ├── gen/                   # flutter_gen assets output — never edit
    │   ├── network/
    │   │   ├── client/            # DioFactory + interceptors (auth, logger, mock logger)
    │   │   └── models/            # AppError, ApiResponse<T>, ApiMetaResponse
    │   ├── routing/
    │   │   ├── app_router.dart    # AppRouter (GoRouter config)
    │   │   ├── app_shell.dart     # Bottom-nav shell for the StatefulShellRoute
    │   │   ├── guards/            # AuthGuard (redirect logic, public routes)
    │   │   └── tabs/              # One StatefulShellBranch per tab (e.g. homeTabBranch)
    │   ├── services/
    │   │   ├── locator/           # GetIt registration (locator.dart)
    │   │   ├── logger/            # getLogger / CustomLogger
    │   │   ├── notifications/     # Firebase Messaging + local notifications
    │   │   └── theme/             # AppTheme, AppColors, AppTypography, theme extensions
    │   └── utils/                 # JsonUtils + JSON converters, validators, permissions
    └── features/<feature>/
        ├── data/
        │   ├── api/               # Retrofit API interface (XApi)
        │   ├── models/            # Feature data models
        │   └── repos/             # Repo contract (XRepo), XRepoImpl, MockXRepo
        └── presentation/
            ├── cubit/             # Cubit + state
            └── pages/             # Screens (XPage) and feature widgets
```

- Keep request/response handling out of pages. A feature owns its data and presentation.
- Don't import another feature's internal files directly; go through a registered contract, a cubit from the locator, or shared `core/` code.

---

## Generated Code — read this first

`build.yaml` writes generated files into a **`gen/` subfolder** next to the source file. Part directives must point there:

```dart
part 'gen/user_model.g.dart';
part 'gen/auth_cubit.freezed.dart';
```

Never write `part 'user_model.g.dart';` — the build will fail.

- `json_serializable` runs with `field_rename: snake` globally, so `firstName` maps to `first_name` automatically. Only add `@JsonKey(name: ...)` when the API key is **not** the snake_case form of the field name.
- `generic_argument_factories: true` is on (used by `ApiResponse<T>`).
- Regenerate after changing models, states, Retrofit APIs or assets:

```bash
fvm dart run build_runner build --delete-conflicting-outputs
```

- `flutter_gen_runner` is pinned to `5.13.0+1`. Don't upgrade it: 5.14.0 breaks `build.yaml` parsing.
- Never edit anything under a `gen/` folder by hand.

---

## State Management — Cubits

- Every feature uses a **Cubit** (never BLoC with events).
- Feature states are a **Freezed union** in `<feature>_state.dart`, declared `part of '<feature>_cubit.dart'`. The cubit file declares `part '<feature>_state.dart';` and `part 'gen/<feature>_cubit.freezed.dart';`.
- States carry data (`AuthState.authenticated(UserModel user)`, `AuthState.error(AppError error)`) — not bare enums.
- Inject repositories through the constructor; the locator wires them up.
- Expose convenience getters on the cubit when callers need them (`isLoggedIn`, `user`).

```dart
// feature_state.dart
part of 'feature_cubit.dart';

@freezed
sealed class FeatureState with _$FeatureState {
  const factory FeatureState.initial() = FeatureStateInitial;
  const factory FeatureState.loading() = FeatureStateLoading;
  const factory FeatureState.loaded(MyModel data) = FeatureStateLoaded;
  const factory FeatureState.error(AppError error) = FeatureStateError;
}
```

```dart
// feature_cubit.dart
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:freezed_annotation/freezed_annotation.dart';

part 'feature_state.dart';
part 'gen/feature_cubit.freezed.dart';

class FeatureCubit extends Cubit<FeatureState> {
  FeatureCubit(this._repo) : super(const FeatureState.initial());
  final FeatureRepo _repo;

  Future<void> fetchData() async {
    emit(const FeatureState.loading());
    final result = await _repo.getData();
    result.match(
      (error) => emit(FeatureState.error(error)),
      (data) => emit(FeatureState.loaded(data)),
    );
  }
}
```

- Use `sealed class` (unions) or `abstract class` (single constructor) with `@freezed` — it works on the current Freezed 2.x and is required by Freezed 3.
- Pages read the cubit from the locator and pass it explicitly: `BlocBuilder<XCubit, XState>(bloc: cubit, ...)`.
- Global cubits (`ThemeCubit`, `LanguageCubit`, `AuthCubit`) are also exposed through `blocProviders` in `locator.dart`.

---

## Data Models

Existing API models are plain `@JsonSerializable()` classes with nullable fields and the lenient converters from `core/utils/json_utils.dart`. Follow `UserModel`:

```dart
import 'package:flutter_app_template/src/core/utils/json_utils.dart';
import 'package:json_annotation/json_annotation.dart';

part 'gen/user_model.g.dart';

@JsonSerializable()
class UserModel {
  @StringConverter()
  final String? id;
  @StringConverter()
  final String? firstName;      // ← maps to first_name automatically
  @JsonKey(defaultValue: [])
  @ListConverter()
  final List<UserRole> roles;
  @DateTimeConverter()
  final DateTime? createdAt;

  const UserModel({this.id, this.firstName, this.roles = const [], this.createdAt});

  factory UserModel.fromJson(Map<String, dynamic> json) => _$UserModelFromJson(json);
  Map<String, dynamic> toJson() => _$UserModelToJson(this);
}
```

- Converters: `StringConverter`, `IntConverter`, `DoubleConverter`, `BoolConverter`, `DateTimeConverter`, `ListConverter`, `Uint8ListConverter`, `IdNamePairConverter`, `IdNamePairListConverter`. Use them for fields the backend may send with an inconsistent type.
- Use `@freezed` instead when the model needs `copyWith`, value equality or union variants (as `ApiResponse<T>` and `AppError` do).
- Never hand-write `fromJson`/`toJson` bodies — always generate.

---

## Networking — Dio, Retrofit, Repositories

The shared `Dio` is created by `DioFactory.create(baseUrl: EnvConfig.baseUrl, interceptors: [...])` and registered in the locator. Never create another `Dio` per request.

Layering per feature:

1. **API** — `data/api/<feature>_api.dart`: a Retrofit `@RestApi()` interface taking the shared `Dio` (see the commented `AuthApi` for the intended shape). Endpoints return `ApiResponse<T>`.
2. **Repo contract** — `data/repos/<feature>_repo.dart`: `abstract class XRepo` with methods returning `Future<Either<AppError, T>>`. Use `Unit` for no payload.
3. **Implementation** — `XRepoImpl` calls the API, unwraps `ApiResponse.data`, and maps failures with `AppError.fromException`.
4. **Mock** — `MockXRepo implements XRepo` returning canned `right(...)` values.

```dart
class FeatureRepoImpl implements FeatureRepo {
  FeatureRepoImpl(this._api);
  final FeatureApi _api;

  @override
  Future<Either<AppError, MyModel>> getData() async {
    try {
      final response = await _api.getData();
      final data = response.data;
      if (data == null) return left(const AppError.unknown());
      return right(data);
    } catch (error) {
      return left(AppError.fromException(error));
    }
  }
}
```

- `ApiResponse<T>` is the standard envelope: `message`, `data`, `meta`. If an endpoint doesn't use it, parse its actual shape.
- `Left(error)` is failure, `Right(data)` is success (`left()`/`right()` helpers are the same).
- Use Dio `FormData`/`MultipartFile` (or Retrofit `@MultiPart`) for uploads.

### AppError

`sealed class AppError` in `core/network/models/app_error.dart`:

| Variant | When |
|---|---|
| `AppError.server(message:, statusCode:, cause:)` | Server returned an error body |
| `AppError.unauthorized()` | 401 |
| `AppError.notFound()` | 404 |
| `AppError.alreadyExists()` | 409 |
| `AppError.network()` | Connection / timeout failures |
| `AppError.unknown(cause:)` | Anything else |

`AppError.fromException(error)` maps `DioException`s to these. Every variant exposes `message` and `code`.

### Interceptors

- `LoggerInterceptor` (real) or `MockLoggerInterceptor` (mock mode) is always installed.
- `AuthInterceptor` adds `Authorization: Bearer <token>` but is **currently commented out** in `locator.dart`. There is no token refresh or retry interceptor — don't assume one.

### Mock mode

`isMockTesting` in `locator.dart` (`kDebugMode && true`) registers `MockAuthRepo` instead of the real repo. `AuthRepoImpl` and `AuthApi` are not implemented yet. When adding a feature, provide both a real and a mock repo and switch on this flag.

---

## Dependency Injection — GetIt

All registrations live in `lib/src/core/services/locator/locator.dart`, in this order: Dio → APIs → Repositories → Cubits.

```dart
locator.registerLazySingleton<FeatureApi>(() => FeatureApi(locator<Dio>()));
locator.registerLazySingleton<FeatureRepo>(
  () => isMockTesting ? MockFeatureRepo() : FeatureRepoImpl(locator<FeatureApi>()),
);
locator.registerLazySingleton<FeatureCubit>(() => FeatureCubit(locator<FeatureRepo>()));
locator.registerFactory<DetailCubit>(() => DetailCubit(locator<FeatureRepo>()));
```

- `registerLazySingleton` for cubits/services that outlive a screen; `registerFactory` for per-screen cubits.
- Register repos by their contract type so mocks can be swapped in.
- `onLoggedIn(GetIt)` is a hook for post-login fetches; it only logs today. Add a GetIt scope only when a feature needs one.

---

## Navigation — GoRouter

- Every routable page declares `static const String routeName = '/kebab-case';`.
- `AppRouter.createRouter()` in `core/routing/app_router.dart` builds the router:
  - `_statefulShellRoute()` — tabbed pages. Each tab is a `StatefulShellBranch` in `core/routing/tabs/` (e.g. `homeTabBranch`, using `CupertinoPage`). Add a tab by adding a branch file and listing it in `branches`.
  - `_authenticationRoutes()` — auth pages (`MaterialPage` with `state.pageKey`).
  - `_otherRoutes()` — everything else.
- `AuthGuard.redirect` handles auth. Unauthenticated users are sent to login except for routes in `AuthGuard.publicRoutes`; add new public pages there.
- `rootNavigatorKey` is the root navigator (used by pop-ups when no context is given).

```dart
context.go(HomePage.routeName);
context.push(ForgotPasswordPage.routeName);
context.push(OtpVerificationPage.routeName, extra: email); // read: state.extra as String
context.push('${ProductPage.routeName}?id=$id');            // read: state.uri.queryParameters['id']
```

Prefer query params for primitives and `extra` for typed objects.

---

## Pages

```dart
class FeaturePage extends StatefulWidget {
  static const String routeName = '/feature';
  const FeaturePage({super.key});

  @override
  State<FeaturePage> createState() => _FeaturePageState();
}

class _FeaturePageState extends State<FeaturePage> {
  final cubit = locator<FeatureCubit>();

  @override
  Widget build(BuildContext context) {
    return DefaultLayout(
      title: context.localization.feature,
      child: BlocBuilder<FeatureCubit, FeatureState>(
        bloc: cubit,
        builder: (context, state) => switch (state) {
          FeatureStateLoading() => const Center(child: CircularProgressIndicator()),
          FeatureStateLoaded(:final data) => _Content(data: data),
          FeatureStateError(:final error) => EmptyData(message: error.message),
          _ => const SizedBox.shrink(),
        },
      ),
    );
  }
}
```

- `StatefulWidget` for pages with local UI state; `StatelessWidget` for pure display.
- Extract private widget classes (`_Content`) instead of long inline builders.
- Don't call `setState` inside a `BlocBuilder`; keep local state in fields on the `State`.

---

## Shared UI Components

Prefer these from `lib/src/core/components/` over raw widgets:

| Need | Use |
|---|---|
| Screen scaffold with app bar | `DefaultLayout(title:, child:, actions:, leading:, onBackPressed:)` |
| Primary/secondary button | `AppButton(label:, onPressed:)` |
| Icon button | `AppIconButton(icon:, onPressed:)`, `OutlinedIcon(icon:, onPressed:)` |
| Checkbox | `AppCheckBox(value:, onTap:, label:)` |
| Text input | `AppTextFormField(inputType: InputType.email, label:)` — types: `email, password, phone, number, text, postalCode, price` |
| Dropdown | `AppDropdownButton(entries:)` / `AppDropdownMenu(entries:)` with `DropdownModel(id:, title:)` |
| Image picker | `AppImagePicker(onImagePicked:)` or `AppImagePicker.showPopUp(context:)` |
| Bottom sheet | `CustomPopUpView.show(context:, view: MyPopUpView())` |
| Dialog | `CustomDialogPopUpView.show(...)`, `AppPopUp(title:, description:, onConfirm:)` |
| Infinite list/grid | `InfiniteScrollView(itemCount:, itemBuilder:, hasNext:, onLoadMore:)` |
| Empty state | `EmptyData(message:)` |
| Loading skeleton | `ShimmerLoadingAnimation(isLoading:, child:)` |
| Collapsible card | `ExpandableOutlinedCard(title:, child:)` |
| LTR/RTL variants | `RTLWrapper(child:, rtlChild:)` |
| Toast | `showTopAlert('msg', isError: true)` / `showTopError('msg')` |
| Snackbar | `context.showSnackBar('msg', isError: true)` |

Bottom-sheet views extend `CustomPopUpView` / `CustomPopUpViewState` and implement `buildContent(BuildContext)`.

---

## Theming

Use the `BuildContext` theme extensions (defined in `app_theme.dart`):

```dart
context.appColors.primary        // also context.theme.appColors.*
context.appTextTheme.title1      // also context.theme.appTextTheme.*
context.appTextTheme.body2.copyWith(color: context.appColors.lightTextColor)
```

- **Typography:** `title1`–`title5` (26/24/22/20/18, bold), `subtitle1`–`subtitle3` (16/14/12, bold), `body1`–`body3` (16/14/12, normal), plus `subtitle*Light` and `body*Light` variants.
- **Colors:** `primary`, `onPrimary`, `secondary`, `onSecondary`, `error`, `onError`, `background`, `onBackground`, `secondaryBackground`, `surface`, `onSurface`, `borderColor`, `textColor`, `lightTextColor`. Static palette in `AppColors`.
- Font is chosen per language (`AppTheme.getFontFamily`: Inter, or IBM Plex Sans Arabic for Arabic). Never hardcode a font family or a color in feature widgets.
- `context.isDarkMode` reads `ThemeCubit`.

---

## Extensions

```dart
// BuildContext
context.localization.someKey
context.width / context.height
context.showSnackBar('msg', isError: false)
context.isDarkMode

// String
'hello'.capitalizeFirst            // "Hello"
'hello world'.capitalizeFirstEachWord
'a b'.removeAllWhitespace
'/a/b/c'.lastPathSegment           // "c"

// Duration
duration.toHHMMSS                  // "01:02:03"
duration.toFormattedTime           // "1h 2m"

// DateTime
date.toMMDD                        // "01/31"
date.toWeekday                     // "Mon"
date.toDateOnly

// Widget (picks the RTL value when the language is Arabic)
widget.paddingDirectional(ltr: EdgeInsets.only(left: 16), rtl: EdgeInsets.only(right: 16))
widget.alignDirectional(ltr: Alignment.centerLeft, rtl: Alignment.centerRight)
```

Date-range presets: `DateSelectionType` + `getDateRange` in `period_extension.dart`. Add new helpers to the matching extension file rather than writing local utilities.

---

## Logging

```dart
final _log = getLogger('ClassName');   // name-match the class
_log.i('Info');
_log.w('Warning');
_log.e('[ERROR methodName] $error');
```

- `getLogger` output is suppressed outside debug builds. `logResponse(json, name:)` dumps a payload in debug only.
- Never use `print()`. `dart:developer`'s `log()` is acceptable for quick traces (existing cubits use it).
- Don't log tokens, passwords or full user payloads.

---

## Local Storage — Hive

Boxes are opened (AES-encrypted, key in `FlutterSecureStorage`) in `core/constants/hive_config.dart`:

| Box name | Variable | Holds |
|---|---|---|
| `user` | `userBox` | User data, tokens |
| `cache` | `cacheBox` | Cached responses |
| `settings` | `settingsBox` | App settings |
| `dev` | `devBox` | Environment, dev flags |
| `localization` | — (`Hive.box('localization')`) | Language preference |
| `persistsData` | `persistsData` | Data that survives logout |

```dart
settingsBox.put('key', value);
final value = settingsBox.get('key', defaultValue: fallback);
```

Add new boxes only in `hive_config.dart` (open it there and expose a variable).

---

## Localization

- ARB files live in `lib/l10n/` (template `app_en.arb`). After editing, run `fvm flutter gen-l10n`; don't edit generated Dart.
- All user-facing strings use `context.localization.key`. Never hardcode UI text.
- `AppError.message` strings are English fallbacks; map them to localized text before showing them.

---

## Environment Config

`EnvConfig` (`core/constants/env_config.dart`) loads dotenv files:

- `EnvConfig.baseUrl` — API host. Never hardcode hosts.
- `EnvConfig.currentEnv`, `EnvConfig.showEnvBanner` — stored in `devBox`, switchable from the dev-mode page.
- `EnvConfig.TEST_EMAIL`, `TEST_PASSWORD`, `TEST_PHONE_NUMBER`, `TEST_OTP` — return `''` outside debug.

Don't commit credentials or production secrets.

---

## Firebase

Only `firebase_core` and `firebase_messaging` are installed. Push notifications go through `core/services/notifications/notification_service.dart`. There is no analytics or Crashlytics setup; add a wrapper service in `core/services/` first if a feature needs them, rather than calling Firebase directly from features.

---

## Naming

| Thing | Convention | Example |
|---|---|---|
| Files | `snake_case.dart` | `auth_repo.dart` |
| Cubit / State | `FeatureCubit` / `FeatureState` | `AuthCubit` / `AuthState` |
| Repo contract / impl / mock | `FeatureRepo` / `FeatureRepoImpl` / `MockFeatureRepo` | `AuthRepo` |
| Retrofit API | `FeatureApi` | `AuthApi` |
| Models | `XModel` or `XResponse` | `UserModel`, `LoginResponse` |
| Screens | `FeaturePage` in `pages/` | `LoginPage` |
| Routes | `/kebab-case` | `/forgot-password` |
| Private widgets / methods | `_PascalCase` / `_camelCase` | `_Content`, `_buildHeader()` |
| Constants | `SCREAMING_SNAKE_CASE` | `APP_NAME` |

---

## Key Dependencies

`flutter_bloc` · `freezed` (2.x) · `json_serializable` · `get_it` · `go_router` · `fpdart` · `dio` + `retrofit` · `hive_flutter` · `flutter_secure_storage` · `flutter_dotenv` · `google_fonts` · `flutter_svg` · `cached_network_image` · `shimmer` · `image_picker` · `permission_handler` · `intl` · `logger` · `firebase_core` + `firebase_messaging` · `connectivity_plus` + `internet_connection_checker` · `flutter_gen` (pinned).

Use `fvm` for every Flutter/Dart command (version in `.fvmrc`).

---

## Checks before submitting changes

- Format touched Dart files and run `fvm flutter analyze`.
- Run `build_runner` if you touched anything with a `part 'gen/...'` directive, and commit the generated files.
- The project has no `test/` folder yet. When adding the first tests, add `bloc_test` and `mocktail` as dev dependencies, put tests under `test/` mirroring `lib/`, and test against the mock repos. Once tests exist, run `fvm flutter test` and add focused tests for changed parsing, cubit transitions or important behavior.
- Report any check you couldn't run.
