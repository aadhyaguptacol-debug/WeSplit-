WeSplit 🧾💸

A clean, intuitive iOS bill-splitting and tip calculation app built with SwiftUI to make dining out with friends effortless.

📱 About The Project

WeSplit (WeSplit-) is a practical SwiftUI utility application designed to take the guesswork out of splitting restaurant checks and calculating tips. Users can enter their check amount, choose the number of people sharing the bill, and select a tip percentage—with real-time updates showing both the grand total and the exact amount owed per person.

This project showcases fundamental SwiftUI patterns including two-way data binding (@State), Form and Section layouts, segmented pickers, locale-aware currency formatting, and keyboard focus management (@FocusState).

🛠️ Built With

SwiftUI — Declarative UI framework for building structured forms, segmented tip controls, and dynamic text displays.

Swift — Handles real-time tip math, per-person division, and safe numeric formatting.

Foundation (Locale & FormatStyle) — Automatically formats currency values according to the user's device region.

Xcode / iOS SDK — Development, debugging, and iOS Simulator testing environment.

✨ Features

Real-Time Bill Calculation: Instantly updates the grand total (check + tip) and individual share as you type or adjust selections.

Flexible Tip Selection: Quick-select segmented picker (10%, 15%, 20%, 25%, or 0%) with visual feedback highlighting zero-tip selections.

Group Size Picker: Easily split checks across any number of people using an interactive SwiftUI Picker.

Locale-Aware Currency Formatting: Automatically adapts currency symbols and decimal formatting to match the user's regional settings.

Smart Keyboard Dismissal: Includes a toolbar Done button powered by @FocusState to cleanly dismiss the decimal pad when finished entering amounts.


📂 Project Structure

WeSplit-/
├── WeSplitApp.swift        # Application entry point
├── ContentView.swift       # Main form UI, tip/split pickers, and calculation logic
└── Assets.xcassets         # App icons, accent colors, and visual assets


📄 License

Distributed under the MIT License. See LICENSE for more information.
