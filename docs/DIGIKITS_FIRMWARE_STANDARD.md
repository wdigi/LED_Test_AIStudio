# DiGiKits Firmware Coding Standard (Draft v0.1)

Scope: Arduino-compatible C++ firmware and libraries for DiGiKits hardware
(AVR, ESP32, RP2040, ESP8266, SAMD21). Rules are tagged **MUST** / **SHOULD** / **MAY**.
Items marked `[ASSUMED]` are my guesses about your preferences; confirm or strike them.

This draft codifies what the Library Studio generators already emit
(`SensorStatus` codes, non-blocking `millis()` timing, `PROGMEM` tables,
`volatile` ISR state) and extends it to a full standard.

## 1. Principles
1. **Never block.** The main loop must stay responsive; hardware is physical and can be unsafe.
2. **Fail visibly.** Every fallible call returns a status; nothing fails silently.
3. **Safe by default.** Outputs power up OFF/low-current; the user opts in to power.
4. **Deterministic memory.** No heap allocation after `begin()`.
5. **One library, one job.** Hardware access sits behind a thin HAL so logic is testable on a PC.

## 2. Naming and layout
- MUST: Library name `PascalCase`, matching the class (`HallFlowMeter`).
- MUST: Types `PascalCase`; methods `camelCase`; members `_leadingUnderscore`; constants `kPascalCase`; macros `DIGI_UPPER_SNAKE`.
- MUST: One public class per header; include guards `DIGI_<NAME>_H`.
- MUST: Arduino 1.5+ layout: `library.properties`, `keywords.txt`, `src/`, `examples/`, `README.md`.
- MUST: Units in names for physical values: `_mv`, `_ma`, `_us`, `_ms`, `_hz`, `_degC`.
- SHOULD: Pin numbers are constructor/`begin()` arguments, never hardcoded in `.cpp`.

## 3. API shape
- MUST: Lifecycle is `begin()` / `update()` / `end()`. `begin()` returns a `Status`, not `bool`.
- MUST: `update()` is non-blocking and safe to call at any rate.
- MUST: Read accessors are `const` and never touch hardware.
- SHOULD: Config via a plain `Config` struct with defaults, not long argument lists.
- MUST NOT: Use `delay()` in library code. Use `millis()` deltas (`now - last >= interval`, wrap-safe).
- MUST NOT: Use `String`, `new`, `malloc` or STL containers on AVR/SAMD. `[ASSUMED]` Allowed on ESP32 only outside hot paths.

## 4. Error handling
- MUST: Use `enum class Status : uint8_t` with `OK = 0`; extend per library, never reuse values.
- MUST: Provide `const char* statusToString(Status)` stored in flash.
- MUST: Validate inputs at the API boundary (range, null, pin validity) and return `ERR_INVALID_ARG`.
- MUST: I2C reads/writes check the bus return code and map it to a status; retry at most 3 times.
- SHOULD: Sensors expose a stale-data timeout and report `ERR_TIMEOUT` rather than a last-known value.
- MUST NOT: Use exceptions or RTTI (`-fno-exceptions -fno-rtti`).

## 5. Memory and types
- MUST: Fixed-width types (`uint8_t`, `int32_t`) for registers, buffers and protocol fields.
- MUST: Constant tables in flash (`PROGMEM` + `pgm_read_*`, wrapped by a portability macro for ESP/RP2040).
- MUST: `constexpr` / `static_assert` for sizes and register maps.
- SHOULD: Avoid `float` on AVR in hot paths; prefer scaled integers (milli-units). `[ASSUMED]`
- MUST: Report worst-case RAM/flash for the smallest target in the README.

## 6. Interrupts and concurrency
- MUST: ISRs only set flags/counters and timestamp with `micros()`; no `Serial`, I2C or allocation.
- MUST: ISR-shared state is `volatile`; multi-byte reads happen inside a critical section.
- MUST: ESP32 ISRs carry `IRAM_ATTR`; document the pin's interrupt capability per MCU.
- SHOULD: Debounce in hardware or by timestamp delta, with the interval configurable.

## 7. Hardware safety (physical AI)
- MUST: Outputs initialise to a safe state before any other setup; `end()` returns them to it.
- MUST: Any actuator or power output has a watchdog/timeout that returns it to safe state if `update()` stalls.
- MUST: LED/power libraries enforce a configurable current limit (`maxCurrent_ma`) by default.
- MUST: Document logic level (3.3 V vs 5 V) and required protection (pull-ups, level shifters, series resistor, bulk capacitor) per example.
- SHOULD: Enable the hardware watchdog in production examples. `[ASSUMED]`
- MUST NOT: Drive mains, motors or heaters from an example without a stated safety note.

## 8. Portability
- MUST: Isolate MCU-specific code in `#if defined(ARDUINO_ARCH_*)` blocks inside one `*_platform.h`.
- MUST: Build-verify every example on at least AVR (Uno), ESP32 and RP2040 in CI.
- SHOULD: Prefer `Wire`/`SPI` references injected by the caller (`TwoWire&`) so alternate buses work.

## 9. Style
- MUST: 4-space indent, no tabs, 100-column limit, braces on every `if`/`for`.
- MUST: `-Wall -Wextra` clean; zero warnings in CI.
- MUST: Doxygen (`///`) on every public symbol, including units and valid ranges.
- SHOULD: Comments explain *why* (datasheet section, timing constraint), not *what*.
- MUST: Magic numbers become named constants with a datasheet reference.

## 10. Examples, docs, versioning
- MUST: Each library ships `BasicRead`, a non-blocking example, and a `Serial Plotter` friendly example.
- MUST: Examples print status via `statusToString`, never raw numbers.
- MUST: SemVer in `library.properties`; breaking API change = major bump; `CHANGELOG.md` maintained.
- MUST: README states supported MCUs, pinout, wiring diagram, power budget, and safety notes.

## 11. Testing and review
- MUST: Pure logic (filters, calibration, state machines) has host-side unit tests with a fake HAL.
- SHOULD: Hardware-in-the-loop smoke test per release on the reference boards. `[ASSUMED]`
- MUST: Code review checks sections 3, 4, 6 and 7 explicitly before merge.

## 12. Automation and AI-generated code
- MUST: Generated libraries (e.g. from Library Studio) pass the same CI as hand-written ones.
- MUST: Generated files carry a header naming the generator and version; hand edits are marked.
- SHOULD: Every rule above that can be machine-checked (naming, `delay()`, `String`, warnings) has a lint rule. `[ASSUMED]`
