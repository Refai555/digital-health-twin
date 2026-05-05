# Submission Checklist

This file maps the assignment requirements to the included implementation.

## Task

Digital Health Twin - Mobile App (Mental Health Module)

## Objective

Build a Flutter mobile application that allows users to track their mood and receive basic insights, simulating a module from a Digital Health Twin platform.

## Part 1: Mobile App (Flutter - Mandatory)

Included in `mobile/lib`.

- Mood Input Screen: `mobile/lib/screens/mood_input_screen.dart`
- Mood History Screen: `mobile/lib/screens/mood_history_screen.dart`
- Insights Screen: `mobile/lib/screens/insights_screen.dart`
- Mood logging: happy, sad, stressed, anxious, and neutral
- Stress level input: 1 to 10 slider
- Sleep hours input: numeric field
- Optional notes: multi-line optional notes field

## Part 2: Backend API

Included in `backend/DigitalHealthTwin.Api`.

- Backend stack: .NET 8 Web API
- `POST /mental/add-mood`: stores a mood entry
- `GET /mental/history`: returns saved mood history
- `POST /mental/analyze`: generates simple rule-based analysis

## Part 3: Mobile-Backend Integration

Included in `mobile/lib/services/mental_health_api.dart`.

- The Flutter app sends mood data to `POST /mental/add-mood`
- The Flutter app fetches mood history from `GET /mental/history`
- The Flutter app displays insights returned by `POST /mental/analyze`
- API base URL is configurable in `mobile/lib/services/api_config.dart`

## Part 4: Insight Logic

Included in `backend/DigitalHealthTwin.Api/Services/MentalHealthService.cs`.

- Low sleep plus high stress creates a warning when recent average sleep is below 6 hours and recent average stress is at least 7.
- Repeated negative mood creates an alert when sad, stressed, or anxious appears at least 3 times in the latest 7 entries.
- Stable entries return supportive feedback.

Example implemented messages:

- "You reported low sleep and high stress. Consider resting and reducing workload."
- "You have reported negative moods several times recently. Consider taking a break or speaking with someone you trust."

## Part 5: UI/UX

Included throughout `mobile/lib/screens` and `mobile/lib/widgets`.

- Clean Material 3 interface
- Bottom navigation for Input, History, and Insights
- Simple input flow with validation
- Clear success and error feedback with snackbars and retry states

## Part 6: Bonus

Not required. The current version prioritizes the mandatory app, backend, integration, and insight logic. Suggested future bonus additions are listed in `README.md`.

## Deliverables

- Flutter app code: `mobile/`
- Backend API code: `backend/`
- README with architecture, API endpoints, and setup instructions: `README.md`
- Demo flow: `docs/DEMO.md`
- Technical explanation and alternatives: `docs/TECHNICAL_EXPLANATION.md`

## Evaluation Criteria Coverage

- Mobile app quality: three-screen Flutter app with validation and feedback
- Backend API design: controller, DTOs, models, and service layer
- Integration quality: separated mobile API service with configurable base URL
- UI/UX clarity: simple input, history, and insight screens
- Logic correctness: explicit low-sleep/high-stress and repeated-negative-mood rules

## Deadline

The project is structured as a 24-hour prototype and keeps setup minimal for quick review.
