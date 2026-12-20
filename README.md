# Ibrahim's Auto

Android OBD-II diagnostic application for Android, written in Java.

## Main project

The repository root contains **Ibrahims Auto v4.0.0**, the latest project snapshot supplied in the source archive.

The main project includes:
- OBD-II powertrain diagnostics and standard Mode 01 data requests.
- Diagnostic trouble-code reading and confirmed code clearing.
- ELM327 adapter diagnostic and capability-rating screens.
- Vehicle-system overview screens for Engine, Transmission, ABS, SRS, IMMO, Oil, Battery, TPMS and Body systems.
- Explicit limitations for enhanced vehicle systems that a generic ELM327 adapter cannot reliably access.

## Historical snapshots

Earlier v2.x and v3.x project snapshots are preserved under `archive/versions/`. They are retained for reference and comparison; the repository root is the primary working version.

See [ARCHIVE_VERSIONS.md](ARCHIVE_VERSIONS.md) for the snapshot index.

## Open in Android Studio

1. Open the repository root (the folder containing `settings.gradle`).
2. Use JDK 17 or a compatible newer JDK.
3. Allow Android Studio to sync the Android Gradle Plugin and dependencies.
4. Connect a supported ELM327 adapter and grant Bluetooth permissions when requested.

The supplied snapshot does not include the Gradle wrapper launch scripts or wrapper JAR. Use an installed Gradle distribution / Android Studio's Gradle integration, or generate a wrapper locally before command-line builds.

## Hardware and safety limitations

A generic ELM327 adapter does not guarantee access to ABS, SRS, TCM, BCM, immobilizer/key programming, TPMS relearn, oil-life reset or other enhanced functions. Screens that require enhanced vehicle-specific access must not be treated as proof that a module was scanned.

Battery voltage from an ECU PID is not a battery load test or state-of-health measurement. Oil temperature is not oil-life percentage. Do not perform ECU coding, immobilizer programming, adaptations or active tests with this project.

## Verification

The archive's v4.0.0 documentation states that the source was not compiled or device-tested in its preparation environment. Build and test with Android Studio and a compatible vehicle/adapter before relying on diagnostic output.

## Repository hygiene

Generated build outputs, Gradle caches, IDE workspace files and machine-specific `local.properties` files are excluded. No API keys or credential values were detected in the curated source files at the time of preparation.
