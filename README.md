# AggieBrief — AI-Powered Interview Intelligence System

> Texas A&M University's smart interview preparation and post-analysis platform powered by AWS & Anthropic Claude.

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter)
![Riverpod](https://img.shields.io/badge/Riverpod-2.x-orange)
![License](https://img.shields.io/badge/license-MIT-green)

---

## Overview

AggieBrief helps Texas A&M interviewers:

1. **Schedule** interviews with automatic AI brief generation
2. **Prepare** with AI-generated interviewer briefs and pre-interview packets
3. **Analyze** post-interview transcripts for key themes, opportunities, and insights

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | Flutter Web (latest stable) |
| State | Riverpod 2.x |
| Navigation | go_router |
| HTTP | Dio |
| File Picking | file_picker |
| Calendar | table_calendar |
| Storage | shared_preferences |
| Fonts | Google Fonts (Space Grotesk + Inter) |
| Backend | AWS API Gateway → Lambda → Anthropic Claude |

---

## Setup

### Prerequisites

- Flutter SDK ≥ 3.0.0 — [Install Flutter](https://docs.flutter.dev/get-started/install)
- Dart ≥ 3.0.0

### Install

```bash
git clone https://github.com/your-org/aggiebrief
cd aggiebrief
flutter pub get
```

### Run (Web)

```bash
flutter run -d chrome --web-renderer html
```

### Build for Production

```bash
flutter build web --release --web-renderer html
```

### Toggle Mock API

In `lib/services/api_service.dart`:

```dart
const bool useMockApi = true;   // mock (default for demos)
const bool useMockApi = false;  // real AWS backend
```

---

## Color Palette

| Token | Hex |
|-------|-----|
| Primary (Maroon) | `#500000` |
| Background | `#0F0F0F` |
| Surface | `#1A1A1A` |
| Success | `#2ECC71` |
| Warning | `#F39C12` |
| Text Primary | `#FFFFFF` |
| Text Secondary | `#A0A0A0` |

---

## Project Structure

```
lib/
├── main.dart                  # App entry point
├── models/
│   └── models.dart            # UserModel, InterviewModel, BriefModel, etc.
├── services/
│   └── api_service.dart       # ApiService + MockApiService
├── providers/
│   └── providers.dart         # Riverpod providers
├── utils/
│   ├── theme.dart             # AppColors, ThemeData, decorations
│   └── router.dart            # go_router config
├── widgets/
│   ├── app_shell.dart         # Sidebar + top bar shell
│   ├── common_widgets.dart    # Reusable UI components
│   └── interview_detail.dart  # Detail panel + modals
└── screens/
    ├── login_screen.dart
    ├── interviews_screen.dart  # Calendar + List views
    ├── schedule_screen.dart
    └── insights_screen.dart
```

---

## API Contract

**Base URL:** `https://api.aggiebrief.com`

All endpoints require: `Authorization: Bearer <jwt_token>`

---

### Authentication

#### `POST /auth/login`

```json
// Request
{ "email": "user@tamu.edu", "password": "..." }

// Response 200
{ "id": "u-001", "name": "John Doe", "email": "user@tamu.edu", "token": "jwt..." }
```

---

### Interviews

#### `GET /interviews`
Returns array of `InterviewModel`.

#### `POST /interviews`
```json
// Request body: InterviewModel (without id, status auto-set to "pending")
// Response 201: created InterviewModel with id
```

#### `GET /interviews/{id}/brief`
Returns `BriefModel` or `null` if still generating.

```json
{
  "companyOverview": "...",
  "marketContext": "...",
  "questions": ["...", "..."],
  "conversationFlow": "...",
  "knowledgeGaps": ["..."]
}
```

#### `GET /interviews/{id}/packet`
Returns `PacketModel` or `null`.

```json
{
  "organizationSummary": "...",
  "foundationalQuestions": ["...", "..."],
  "aiDiscoveries": "..."
}
```

#### `POST /interviews/{id}/send-email`
Triggers sending the pre-interview packet to the interviewee. Returns `204 No Content`.

#### `POST /interviews/{id}/transcript`
Multipart form: `file` (optional) + `text` (optional string).
Returns `202 Accepted`.

#### `GET /interviews/{id}/insights`
Returns `InsightsModel` or `null` if not ready.

```json
{
  "keyThemes": ["..."],
  "opportunities": ["..."],
  "challenges": ["..."],
  "notableQuotes": ["..."],
  "followUpActions": ["..."],
  "sentimentScore": 0.78
}
```

---

### Aggregate Insights

#### `GET /insights/summary`

```json
{
  "totalInterviews": 12,
  "briefsGenerated": 10,
  "transcriptsAnalyzed": 7,
  "avgPrepTimeSaved": 3.5
}
```

---

## Access Control

- Login restricted to `@tamu.edu` email addresses
- JWT stored in `SharedPreferences` and included in all API requests as `Bearer` token

---

## Demo Notes

The app ships with `useMockApi = true` and three pre-seeded mock interviews:

| Company | Status |
|---------|--------|
| Dell Technologies | Brief Ready |
| Chevron Corporation | Pending |
| H-E-B Grocery | Completed |

The Dell Technologies interview includes a full 8-question brief, pre-interview packet, and sample insights for demo purposes.

---

## License

MIT © Texas A&M University — AggieBrief Team
