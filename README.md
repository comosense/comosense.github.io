# [CoMoSense](https://github.com/comosense/)

A collection of software projects and tools developed by CoMoSense.

## [Calculator](https://github.com/comosense/Calculator)

A simple Wear OS calculator for everything from everyday arithmetic to scientific functions.

[![Get it on Google Play](https://img.shields.io/badge/Google_Play-Download-414141?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.gmail.comosense.calculator)

[Get it on Google Play](https://play.google.com/store/apps/details?id=com.gmail.comosense.calculator)

* **Keypad layout**: Optimized for round smartwatch displays
* **Scientific functions**: Roots, powers, factorials, logs & trig (RAD/DEG)
* **Calculation history**: Save up to 50 results and paste them into formulas
* **Adjustable precision**: Choose from 8 to 64 digits

## [assist](https://github.com/comosense/assist/)

A command-line AI assistant.

* **Smart Shell Detection**: Automatically detects whether to target a POSIX shell (`sh`) or PowerShell (`pwsh`/`powershell`) based on the environment.
* **Cross-Platform**: Seamlessly works across Linux, macOS, and Windows.
* **Interactive Execution**: Preview, execute, or copy generated commands to your clipboard.
* **Simple Model Selection**: Select an AI model using the `provider:model` syntax.

## [nnnvr](https://github.com/comosense/nnnvr/)

A lightweight, minimalist Network Video Recorder (NVR) for RTSP-compatible IP cameras.

* **Multi-Camera Recording**: Simultaneously records multiple IP camera streams via RTSP.
* **Flexible Recording**: Configurable video codecs, audio codecs, containers, frame rates, and recording options through FFmpeg.
* **Stream Monitoring**: Monitors recording activity and automatically restarts streams when recording stops unexpectedly.
* **Storage Management**: Automatically removes old archived recordings based on disk usage thresholds.
* **Logging**: Built-in log management with configurable log rotation and retention.

## [gacs](https://github.com/comosense/gacs/)

A deterministic ASCII character generator.

* **Deterministic Generation**: For a given seed, salt, character set, rule, and output length, the same inputs always produce the same character sequence.
* **File-Based Salt**: Uses the exact binary contents of any local file as an additional input, including images, documents, and audio files.
* **Flexible Predefined Character Sets**: Offers four built-in base sets optimized for different use cases
