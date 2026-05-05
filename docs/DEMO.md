# Demo Guide

Use this flow for a short demo or screen recording.

## 1. Start the Backend

```powershell
dotnet run --project backend/DigitalHealthTwin.Api/DigitalHealthTwin.Api.csproj
```

Expected API URL:

```text
http://localhost:5000
```

## 2. Start the Flutter App

Android emulator:

```powershell
cd mobile
flutter pub get
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:5000
```

iOS simulator, desktop, or web:

```powershell
cd mobile
flutter pub get
flutter run --dart-define=API_BASE_URL=http://localhost:5000
```

## 3. Demo the Mood Input Screen

- Open the Input tab.
- Select a mood such as `stressed`.
- Set stress level to 8 or higher.
- Enter sleep hours below 6.
- Add an optional note.
- Save the mood entry.
- Confirm the success snackbar appears.

## 4. Demo the Mood History Screen

- Open the History tab.
- Confirm the saved mood entry appears.
- Pull to refresh if needed.
- Show mood, timestamp, stress level, sleep hours, and notes.

## 5. Demo the Insights Screen

- Add at least three negative entries such as `sad`, `stressed`, or `anxious`.
- Keep stress high and sleep low for those entries.
- Open the Insights tab.
- Tap refresh.
- Confirm the app displays warnings for low sleep plus high stress and repeated negative mood.

## Suggested Screenshots

- Mood Input Screen with a selected mood and completed fields
- Success snackbar after saving
- Mood History Screen showing multiple entries
- Insights Screen showing average stress, average sleep, entry count, negative mood count, and warning messages
