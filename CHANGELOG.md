# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [9.0.0] - 2026-12-25

### Changed

- Bumped `tools.jackson.core:jackson-databind` from **3.3.0** → **3.3.1**
- Bumped `org.apache.httpcomponents.client5:httpclient5-fluent` from **5.6.5** → **5.7**
- Bumped `org.wiremock:wiremock` from **3.13.2** → **3.13.3**
- Bumped `org.apache.maven.plugins:maven-surefire-plugin` from **3.6.1** → **3.7.0**

### Breaking Changes ⚠️

- **Renamed `Prediction.predictionType()` to `Prediction.type()`.**
- **Renamed `Arrival.destinationStationId()` to `Arrival.destinationStopId()`.** The value is a stop ID, so the old
  name was incorrect. The value itself is unchanged.
- **Renamed `LocationTrain.destinationStationId()` to `LocationTrain.destinationStopId()`**, for the same reason.

## [8.0.2] - 2026-11-23

### Changed

- Bumped `tools.jackson.core:jackson-databind` from **3.2.4** → **3.3.0**

## [8.0.1] - 2026-10-31

### Changed

- Bumped `tools.jackson.core:jackson-databind` from **3.2.3** → **3.2.4**
- Bumped `org.apache.httpcomponents.client5:httpclient5-fluent` from **5.6.4** → **5.6.5**

## [8.0.0] - 2026-10-16

### Added

- `StationsApi.builder()` — `StationsApi` is now a standalone, unauthenticated entry point (no API key required),
  constructed via `StationsApi.builder().build()`. The builder accepts an optional `url(String)` override for the
  station data source.

### Changed

- An invalid stations URL now causes `Cta4jTrainException` to be thrown from `StationsApi.Builder.build()` instead
  of from `StationsApi.list()`.

### Breaking Changes ⚠️

- **Removed `TrainApi.stations()`.** Use `StationsApi.builder().build()` instead.
- **Removed `TrainApi.Builder.stationsUrl(String)`.** Use `StationsApi.Builder.url(String)` instead.

## [7.0.1] - 2026-10-14

### Changed

- Bumped `org.slf4j:slf4j-api` from **2.0.18** → **2.0.20**
- Bumped `tools.jackson.core:jackson-databind` from **3.2.1** → **3.2.3**
- Bumped `org.apache.httpcomponents.client5:httpclient5-fluent` from **5.6.2** → **5.6.4**
- Bumped `org.jspecify:jspecify` from **1.0.0** → **1.0.1**
- Bumped `org.junit.jupiter:junit-jupiter` from **6.1.2** → **6.1.3**
- Bumped `ch.qos.logback:logback-classic` from **1.6.0** → **1.6.5**

## [7.0.0] - 2026-08-01

### Added

- A new `AlertApi` composed entry point for the CTA Customer Alerts API, unauthenticated and constructed via
  `AlertApi.builder().build()` (no API key required).
  - `RouteStatusApi`, exposing route/line service status (`list()`, `findByTypes`, `findByBusRouteIds`,
    `findByLines`, `findByStationId`).
  - `DetailedAlertsApi`, exposing detailed service alerts (`list(AlertsQuery)`, plus filtered lookups by bus
    route IDs, train lines, and station IDs).
  - New domain models (`RouteStatus`, `Alert`, `ImpactedService`, `Severity`, `AlertTrainLine`, `ServiceType`),
    feature-specific exceptions (`Cta4jRouteStatusException`, `Cta4jDetailedAlertsException`, both extending
    the new shared `Cta4jAlertException`), and error-code enums (`RouteStatusErrorCode`,
    `DetailedAlertsErrorCode`).
- `ArrivalsApi.findByMapIds`/`findByStopIds` — multi-value lookups accepting up to 4 map/stop IDs per request
  (`MapArrivalsQuery`/`StopArrivalsQuery`, plus `Collection<String>` convenience overloads), alongside the
  existing single-ID `findByMapId`/`findByStopId`.
- `PredictionsApi.findByStopIds`/`findByVehicleIds` — convenience overloads accepting a bare
  `Collection<String>` without requiring a full `StopPredictionsQuery`/`VehiclePredictionsQuery` to be
  constructed, matching `ArrivalsApi`'s equivalent overloads.

### Changed

- `TrainLine.fromCode(String)` no longer throws `IllegalArgumentException` for an unrecognized code; it now
  returns `null` and logs a warning, matching the `@Nullable`-based degrade pattern used elsewhere in the SDK.
- `ArrivalsErrorCode.fromCode`/`FollowErrorCode.fromCode`/`LocationsErrorCode.fromCode` no longer fall back to
  an `UNKNOWN` constant for an unrecognized code; they now return `null`, matching the same degrade pattern as
  `TrainLine.fromCode`.
- Renamed `VehiclesApi.findByIds`'s parameter from `ids` to `vehicleIds`, and `findById`'s parameter from `id`
  to `vehicleId`, for consistency with `StopsApi`/`PatternsApi`'s equivalent methods.
- Bumped `tools.jackson.core:jackson-databind` from **3.2.0** → **3.2.1**
- Bumped `org.apache.httpcomponents.client5:httpclient5-fluent` from **5.6.1** → **5.6.2**
- Bumped `ch.qos.logback:logback-classic` from **1.5.38** → **1.6.0**

### Breaking Changes ⚠️

- **Builder constructors are now `private`** on all query-parameter builders (`StopPredictionsQuery`,
  `VehiclePredictionsQuery`, `MapArrivalsQuery`, `StopArrivalsQuery`, `AlertsQuery`, `BusRouteAlertsQuery`,
  `LineAlertsQuery`, `StationAlertsQuery`). Construct instances via the static `builder(...)` factory method
  only.
- Renamed `StopsPredictionsQuery`/`VehiclesPredictionsQuery` to `StopPredictionsQuery`/`VehiclePredictionsQuery`
  for consistency with the rest of the query-builder naming.
- `MapArrivalQuery`/`StopArrivalQuery` have been renamed and reshaped to `MapArrivalsQuery`/`StopArrivalsQuery`:
  the single `String mapId`/`stopId` component is now a `List<String> mapIds`/`stopIds` component (max 4 IDs).
- `ArrivalsApi.findByMapId(MapArrivalQuery)`/`findByStopId(StopArrivalQuery)` have been renamed to
  `findByMapIds(MapArrivalsQuery)`/`findByStopIds(StopArrivalsQuery)` to match the new query types.
- `ArrivalsErrorCode.UNKNOWN`/`FollowErrorCode.UNKNOWN`/`LocationsErrorCode.UNKNOWN` have been removed; code
  that referenced these constants directly (e.g. `switch` statements, equality checks) must handle `null`
  instead.
- `MapArrivalsQuery.Builder.maxResults`/`StopArrivalsQuery.Builder.maxResults` now take `int` instead of
  `Integer`; passing `null` no longer compiles.
- `Arrival.line`/`TrainLocations.line` are now `@Nullable`, a direct consequence of `TrainLine.fromCode` no
  longer throwing — code that assumed either was always non-null must add a null check.
- `LocationsApi.findAll()` has been renamed to `LocationsApi.list()`.

## [6.0.0] - 2026-07-05

### Added

- Comprehensive test suite covering `*ApiImpl` classes (WireMock integration tests), MapStruct mappers, domain
  models, enums, query objects, and qualifiers.
- `@throws` javadoc documented on every public API method that may throw on error or parse failure, using the
  feature-specific exception type (e.g. `Cta4jBusException` on bus interfaces; `Cta4jArrivalsException`/
  `Cta4jFollowException`/`Cta4jLocationsException`/`Cta4jTrainException` on train interfaces).
- Structured exception hierarchy: `Cta4jBusException` (bus, shared across every feature) and `Cta4jTrainException`
  (train, shared across every feature; used directly by `StationsApiImpl` and train `Qualifiers`), plus
  feature-specific `Cta4jArrivalsException`/`Cta4jFollowException`/`Cta4jLocationsException`, each exposing a
  `getRawErrorCode()`/`getErrorCode()` pair backed by the new `ArrivalsErrorCode`/`FollowErrorCode`/
  `LocationsErrorCode` enums (verified against the CTA Train Tracker API's documented error codes).
- `Cta4jException.getEndpoint()` — a required, always-populated accessor for the endpoint or URL associated with
  any exception the SDK throws.

### Changed

- Internal wire layer refactored: the generic `CtaBustimeResponse<T>` envelope replaced with feature-specific typed
  response records per endpoint, improving type safety and removing cross-feature coupling.
- `CtaError` (bus) refactored from a concrete record to an interface, allowing each feature to define its own typed
  error record with resource-specific fields for accurate not-found classification.
- Bumped `tools.jackson.core:jackson-databind` from **3.1.3** → **3.2.0**

### Breaking Changes ⚠️

- `StopsPredictionsQuery.Builder.maxResults` and `VehiclesPredictionsQuery.Builder.maxResults` now take `int`
  instead of `Integer`; passing `null` no longer compiles.
- `StopsPredictionsQuery` and `VehiclesPredictionsQuery` now throw `IllegalArgumentException` at construction time
  when more than 10 IDs are supplied, instead of deferring to the CTA API's own error response.
- `Cta4jException.getMessage()` no longer includes the `"Error response from %s: ..."` prefix; it now returns
  CTA's raw reported text unmodified, since `getEndpoint()` and the error-code accessors now carry that context as
  structured fields.

## [5.0.0] - 2026-05-22

### Changed

- Renamed `route` field to `routeId` on `Vehicle` and `Prediction` records for consistency with the rest of the API.

### Breaking Changes ⚠️

- `Vehicle.route()` has been renamed to `Vehicle.routeId()`.
- `Prediction.route()` has been renamed to `Prediction.routeId()`.

## [4.1.0] - 2026-05-21

### Added

- `PredictionsApi.findByStopId(String stopId)` — a convenience default method that retrieves predictions for a single
  stop ID without requiring a full `StopsPredictionsQuery` to be constructed.

### Changed

- Bumped `tools.jackson.core:jackson-databind` from **3.1.2** → **3.1.3**
- Bumped `org.apache.httpcomponents.client5:httpclient5-fluent` from **5.6** → **5.6.1**
- Bumped `org.slf4j:slf4j-api` from **2.0.17** → **2.0.18**

## [4.0.3] - 2026-04-14

### Changed

- Bumped `tools.jackson.core:jackson-databind` from **3.1.1** → **3.1.2**

## [4.0.2] - 2026-04-06

### Changed

- Updated project URL from `cta4j.com` to `https://github.com/lbkulinski/cta4j-java-sdk`.
- Bumped `tools.jackson.core:jackson-databind` from **3.1.0** → **3.1.1**

## [4.0.1] - 2026-03-15

### Changed

- Updated project URL from `cta4j.app` to `cta4j.com`.
- Excluded internal packages from published Javadoc.

## [4.0.0] – 2026-03-15

### Added

- JSpecify nullability annotations (using `@NullMarked` / `@Nullable`) on public API types and methods for improved
  nullability contracts.
- `org.jspecify:jspecify:1.0.0` dependency to provide these annotations.
- A new composed Bus API surface (`BusApi`) that exposes domain-specific sub-APIs (e.g. routes, stops, vehicles,
  predictions, detours) instead of a flat client.
  - Dedicated API interfaces for each Bus domain (e.g. `RoutesApi`, `StopsApi`, `VehiclesApi`, `PredictionsApi`,
    `DetoursApi`, etc.), improving discoverability and separation of concerns.
  - Clear separation between public domain models, internal wire models, and implementation details, enabling safer
    evolution of the SDK.
- A new composed Train API surface (`TrainApi`) that similarly organizes train-related functionality into
  domain-specific sub-APIs.
  - Dedicated API interfaces for each Train domain (e.g. `StationsApi`, `ArrivalsApi`, `FollowApi`, etc.), improving
    discoverability and separation of concerns.
  - Clear separation between public domain models, internal wire models, and implementation details, enabling safer
    evolution of the SDK.

### Changed

- Major refactor of the Bus/Train API architecture, replacing the previous flat `Bus/TrainClient`-style interface with
  a hierarchical, capability-based API.
- Method names across the Bus/Train API were aligned to more consistent, domain-driven naming conventions.
- Error-handling behavior for some Bus/Train endpoints was standardized to better reflect CTA API semantics.
- Package structure was reorganized to clearly distinguish public APIs, internal implementations, and wire / CTA
  response models.
- Public APIs are now explicitly null-annotated, tightening contracts and surfacing potential misuse at compile time.
- Bumped `tools.jackson.core:jackson-databind` from **3.0.4** → **3.1.0**
- Bumped `org.jetbrains:annotations` from **26.0.2-1** → **26.1.0**

### Removed

- Deprecated or legacy Bus/Train client entry points that no longer fit the new API model.

### Breaking Changes ⚠️

- This release is not source-compatible with earlier versions.
- Consumers must migrate from the previous Bus/Train client interfaces to the new `BusApi`/`TrainApi` and its sub-APIs.
- Method signatures, return types, and package names for Bus/Train-related APIs have changed as part of the refactor.

## [3.0.4] - 2025-12-30

### Changed

- Bumped `tools.jackson.core:jackson-databind` from **3.0.2** → **3.0.3**
- Bumped `org.apache.httpcomponents.client5:httpclient5` from **5.5.1** → **5.6**
- Bumped `org.apache.maven.plugins:maven-source-plugin` from **3.3.1** → **3.4.0**
- BREAKING CHANGE: Removed `module-info.java`, dropping explicit JPMS module support. The library is now an automatic module, which may change the effective module name and impact consumers using the Java module system.

## [3.0.3] - 2025-11-28

### Changed

- Changed edge case where coordinates could be null in Follow Train API responses.
  - If both the position is `null` and the arrivals list is empty, an empty `Optional` is returned.

## [3.0.2] - 2025-11-28

### Fixed

- Fixed edge case where coordinates could be null in Follow Train API responses.

## [3.0.1] - 2025-11-28

### Changed

- Separated GitHub Actions workflows for build and release.
- Corrected LICENSE file copyright.
- Migrated from `jackson-databind` `2.20.1` to `3.0.2`.

## [3.0.0] - 2025-10-18

### Added

- A new type `UpcomingBusArrival` representing upcoming bus arrival information.
- A new type `BusCoordinates` representing bus coordinates (latitude, longitude, heading).
- An `arrivals` field of type `List<UpcomingBusArrival>` has been added to the `Bus` class to provide information about upcoming bus arrivals.

### Changed

- BREAKING CHANGE: Organized classes into packages by functionality:
  - `com.cta4j.bus` for bus-related classes
  - `com.cta4j.train` for train-related classes
  - `com.cta4j.common` for shared/common classes
- BREAKING CHANGE: Public concrete client classes replaced by interfaces with a fluent `Builder` API (e.g. `BusClient`, `TrainClient`)
  - Create clients via `XxxClient.builder()...build()` instead of instantiating implementation classes.
- BREAKING CHANGE: The `Bus` class has moved latitude, longitude, and heading fields into a field of type `BusCoordinates`.
- Implementation classes are now internal and may be excluded from source/javadoc artifacts.

## [2.0.2] - 2025-10-17

### Removed

- `ch.qos.logback:logback-classic:1.5.19`
- `ch.qos.logback:logback-core:1.5.19`

## [2.0.1] - 2025-10-17

### Added

- Dependency: logback-core 1.5.19
  - Temporary fix for vulnerability in logback-classic (CVE-2025-11226)

### Changed

- Bumped org.apache.maven.plugins:maven-javadoc-plugin from 3.8.0 to 3.12.0
- Bumped org.apache.maven.plugins:maven-gpg-plugin from 3.2.4 to 3.2.8

## 2.0.0 - 2025-10-17

### Added

- Dependency: org.jetbrains.annotations 26.0.2-1
- `Train` class and `getTrain` method in `TrainClient` class.
- `@ApiStatus.Internal` and `@JsonIgnoreProperties(ignoreUnknown = true)` to relevant internal classes.

### Changed

- Improve `HttpUtils` response handling.
- Improve handling for erroneous responses from the CTA API.
- Update `exports` statements to `opens` statements in `module-info.java` for Jackson reflection compatibility.

### Removed

- `TrainLocation` class and `getTrainLocation` method in `TrainClient` class.
- Internal classes from Maven Javadoc and source JARs.

## 1.3.0 - 2025-10-12

### Added

- Additional validation and logging during deserialization of CTA API responses.
- `exports` statements in `module-info.java` for Jackson reflection compatibility.
- `logback.xml` configuration file for logging.

### Changed

- Maven compiler target and source to 21 from 25 for increase compatibility.
- Various primitive type fields to wrapper classes or `String` to handle null values from the CTA API.

## 1.2.0 - 2025-10-12

### Added

- JavaDoc comments for all public classes and methods.

## 1.1.0 - 2025-10-12

### Added

- JavaDoc comments for some public classes and methods.
- `Bus` class and `getBus` method in `BusClient` class.

### Changed

- Improve serialization of responses from the CTA API.

### Removed

- `Vehicle` class and `getVehicle` method in `BusClient` class.
- `parseString` method from `BusPredictionType` enum.
- `fromExternal` method from `Detour` class.
- `fromExternal` method from bus `Route` class.
- `fromExternal` method from `Stop` class.
- `fromExternal` method from `StopArrival` class.
- `parseString` method from train `Route` enum.
- `fromExternal` method from `StationArrival` enum.
- `fromExternal` method from `TrainCoordinates` class.
- `fromExternal` method from `UpcomingTrainArrival` enum.
- `com.cta4j.util` export from `module-info.java`.

## 1.0.0 - 2025-10-10

### Added

- Initial release of SDK
- `TrainClient` class with methods to interact with CTA Train API.
- `BusClient` class with methods to interact with CTA Bus API.

[Unreleased]: https://github.com/lbkulinski/cta4j-java-sdk/compare/v9.0.0...HEAD
[9.0.0]: https://github.com/lbkulinski/cta4j-java-sdk/compare/v8.0.2...v9.0.0
[8.0.2]: https://github.com/lbkulinski/cta4j-java-sdk/compare/v8.0.1...v8.0.2
[8.0.1]: https://github.com/lbkulinski/cta4j-java-sdk/compare/v8.0.0...v8.0.1
[8.0.0]: https://github.com/lbkulinski/cta4j-java-sdk/compare/v7.0.1...v8.0.0
[7.0.1]: https://github.com/lbkulinski/cta4j-java-sdk/compare/v7.0.0...v7.0.1
[7.0.0]: https://github.com/lbkulinski/cta4j-java-sdk/compare/v6.0.0...v7.0.0
[6.0.0]: https://github.com/lbkulinski/cta4j-java-sdk/compare/v5.0.0...v6.0.0
[5.0.0]: https://github.com/lbkulinski/cta4j-java-sdk/compare/v4.1.0...v5.0.0
[4.1.0]: https://github.com/lbkulinski/cta4j-java-sdk/compare/v4.0.3...v4.1.0
[4.0.3]: https://github.com/lbkulinski/cta4j-java-sdk/compare/v4.0.2...v4.0.3
[4.0.2]: https://github.com/lbkulinski/cta4j-java-sdk/compare/v4.0.1...v4.0.2
[4.0.1]: https://github.com/lbkulinski/cta4j-java-sdk/compare/v4.0.0...v4.0.1
[4.0.0]: https://github.com/lbkulinski/cta4j-java-sdk/compare/v3.0.4...v4.0.0
[3.0.4]: https://github.com/lbkulinski/cta4j-java-sdk/compare/v3.0.3...v3.0.4
[3.0.3]: https://github.com/lbkulinski/cta4j-java-sdk/compare/v3.0.2...v3.0.3
[3.0.2]: https://github.com/lbkulinski/cta4j-java-sdk/compare/v3.0.1...v3.0.2
[3.0.1]: https://github.com/lbkulinski/cta4j-java-sdk/compare/v3.0.0...v3.0.1
[3.0.0]: https://github.com/lbkulinski/cta4j-java-sdk/compare/v2.0.2...v3.0.0
[2.0.2]: https://github.com/lbkulinski/cta4j-java-sdk/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/lbkulinski/cta4j-java-sdk/compare/v2.0.0...v2.0.1
