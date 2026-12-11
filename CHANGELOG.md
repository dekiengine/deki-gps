# Changelog

Notable changes to `deki-gps`. Engine and editor changes are in the
[engine changelog](https://github.com/dekiengine/deki-engine/blob/master/CHANGELOG.md).

A package's `minEngine` names the engine version it needs. Before 1.0 a
breaking change bumps the minor across the editor, the engine and every
package together, so a package with no changes of its own is still released
alongside one that has them.

## Unreleased

### Changed
- Code moved off C idioms, with no change in behaviour: `()` in place of
  `(void)` in parameter lists, `std::size` in place of `sizeof` division.

## 0.50.0

### Added
- **Says what a device needs** (`deviceNeeds`: `gps`): a game that uses
  this package is listed in the Deki store as needing a GPS.

## 0.40.0

### Changed
- `minEngine` 0.40.0: built against engine 0.40.0. A build of this package
  from before does not load and is rebuilt.

## 0.22.0

### Changed
- Translations are keyed by the editor's names with their acronyms ("I2C Port",
  "SPI Host" rather than "I 2c Port", "Spi Host"), which the 0.22 editor shows.
- `minEngine` 0.22.0: built against engine 0.22.0. A build of this package
  from before does not load and is rebuilt.

## 0.20.0

### Fixed
- The component display names the translation check had missed are translated into Japanese, Simplified Chinese and Korean.

## 0.19.0

### Changed
- `minEngine` 0.19.0: built against engine 0.19.0, whose component metadata records the package each class is in. A build of this package from before does not load and is rebuilt.

### Added
- Japanese, Simplified Chinese and Korean: `editor/lang/ja.json`, `zh.json`
  and `ko.json` translate the names, tooltips and enum values this
  package's components show in the Inspector.

## 0.18.2

### Added
- `IDekiGPS::Status()`: sentences read, satellites in view (all
  constellations) and in use, altitude, and the serial speed. Indoors, where
  there may never be a fix, it shows whether the receiver is talking and how
  the search is going.
- `baudRate` 0 on NEO6MGPSComponent finds the speed: 9600, 38400, 115200,
  57600 and 4800 are tried until a valid sentence arrives. For a board that
  ships with more than one kind of module (the LilyGO T-Deck Plus: L76K or
  u-blox M10).
- Reads $--GGA and $--GSV besides $--RMC, from any talker.
- `DekiGPSStatus::bytes`: bytes read from the receiver, valid or not. With
  no sentences, bytes mean a wrong speed; none, a wrong pin or no power.

### Fixed
- **A device never read its GPS.** Nothing called the NMEA driver's update,
  so its UART was never read and there was never a fix. NEO6MGPSComponent now
  updates it every frame.
- A position sentence with an empty field (no course, as when standing
  still) shifted every field after it, losing the date and time: fields were
  split with strtok, which skips empty ones.

## 0.18.0

### Changed
- `minEngine` 0.18.0. Reflection ABI 21: the package must be rebuilt.
- **Names follow the code style** (deki-engine/docs/codestyle): types, functions and enum values are PascalCase, constants kPascalCase, members m_PascalCase, locals and parameters camelCase. The code is formatted with clang-format 22.
- The functions the editor finds by name are PascalCase: DekiGPSRegisterComponents, DekiGPSGetAutoComponentCount, DekiGPSEnsureRegistered and the rest. Built against engine ABI 21; a build of this package from before does not load and is rebuilt.
- Renamed: the fix's `utc_epoch` and `utc_valid` are `utcEpoch` and `utcValid`.

### Removed
- The former names from before 0.16.0 (bare class names, and deki-gpio's
  `DekiEsp32::ESP32PinSetup`). A scene that old is upgraded with 0.17 first.

## 0.17.0

### Changed
- `minEngine` 0.17.0. Reflection ABI 20: the package must be rebuilt.
- No longer declares the ESP-IDF `driver` component, which nothing here used
  and which ESP-IDF 6 deprecates.

## 0.16.0

### Changed
- **The location lookup waits for Play.** It was registered to run when the
  editor finished loading packages, so merely opening a project sent a request
  to a third party. It is registered for the Play phase now, which is the point
  at which the user has asked for the game to run. A built game is unchanged:
  the setup runs when the package starts.
- **The desktop backend asks ipwho.is, over HTTPS, instead of ip-api.com.** The
  old endpoint was plain HTTP, because that service sells encryption as a paid
  feature, so the machine's address travelled in the clear. Its free tier also
  restricted use to "a non-commercial purpose and in a non-commercial
  environment", a restriction every developer shipping a game inherited from
  the engine without ever being told. ipwho.is permits commercial use on its
  keyless free endpoint, and its quota is counted per calling address, so one
  game's players never share a budget.
- **The answer is cached for an hour**, in `S:/deki-gps-location.txt`. The
  lookup runs once per process, so without a cache that outlives the process
  every restart while testing was another request and another disclosure. A
  missing, unreadable, truncated or future-dated file is a cache miss, never an
  error. Delete the file to force a fresh lookup.
- **Moved into the `DekiGps` namespace.** Every component was declared at global
  scope, which made its identity a bare class name — the name a scene file
  stores and the name the registry keys on — so two packages defining one name
  collided there with nothing to tell them apart. Each component carries
  `DEKI_FORMER_NAME` with the name it was saved under before, so existing
  scenes load unchanged and are written back qualified on the next save.
  Code naming these types needs the namespace: `using namespace DekiGps;` or a
  qualified name.
- Enum properties are stored by name rather than by number, so appending to an
  enum or reordering one no longer changes what a saved scene means. Files
  written before this still read.
- `minEngine` 0.16.0. Reflection ABI 17: the package must be rebuilt.

## 0.15.0

### Changed
- No changes of its own. Released alongside engine 0.15.0 so `minEngine`
  tracks the engine version.
