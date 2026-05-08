# AgriHive

<div align="center">

### AgriHive is a pocket companion built with Indian farmers in mind; turn weather forecasts into early, preventive steps before heat waves or heavy rains catch your crops off guard; snap a field photo when something looks wrong so disease can surface sooner than the eye alone might spot it; ask questions in everyday language; and keep every plot organised in one calm place.

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](https://docs.flutter.dev/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)](https://firebase.google.com/)

<p align="center">
  <a href="https://github.com/yogitaranwa">⭐ Star this repo</a>
  &nbsp;·&nbsp;
  <a href="https://agrihive-c8f6b.web.app/">Live web app</a>
  &nbsp;·&nbsp;
  <a href="https://agrihive-server91.onrender.com/">Backend API</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/yogitaranwa?tab=repositories">More projects</a>
</p>

</div>

---

## Demo

<p align="center">
  <video src="Demo.mp4" width="720" controls playsinline muted></video>
</p>

<p align="center">
  <strong><a href="https://drive.google.com/file/d/1zPgJ5u0I52d72nZ5GVliRRc1OPetba10/view">▶ Watch demo on Google Drive</a></strong>
</p>

---

## Overview

**AgriHive** pairs a **Flutter** app with a **Python Flask** API. **Firebase** handles sign-in and stores crops, chats, and profiles in **Firestore**. **Google Gemini** powers the farming chat and explains disease predictions; **OpenWeatherMap** feeds local conditions; a **custom Keras CNN** (13 disease classes) runs via **Hugging Face**. The idea is simple tooling that respects real routines in the field.

**Live deployments**

| Surface | URL |
|--------|-----|
| **Web app** | [https://agrihive-c8f6b.web.app](https://agrihive-c8f6b.web.app) |
| **REST API** | [https://agrihive-server91.onrender.com](https://agrihive-server91.onrender.com) |

Architecture, caching, Firestore layout and full endpoint specs: **[Backend/docs/TECHNICAL DOCUMENTATION.md](Backend/docs/TECHNICAL%20DOCUMENTATION.md)**.

---

## Problem

Weather swings and crop illness often show up **before** a farmer has time for a long clinic visit or a dense advisory portal. Many apps talk **at** users instead of **with** them, and few tie **your crops**, **nearby weather** and **a quick photo check** into one calm mobile flow.

---

## Solution

AgriHive keeps the heavy lifting on the server but the **experience** on the phone: sign in, manage crops, read weather-aware tips and use chat plus image upload when you need a second opinion. Data stays scoped per Firebase user; the API validates `user_id` on protected routes.

| Piece | What it does |
|-------|----------------|
| **Flutter app** | Auth, home weather & suggestions, crop CRUD, Dash Chat 2, image picker uploads |
| **Flask API** | Gemini, OpenWeather, Hugging Face model, Firestore reads/writes |
| **Firebase** | Email/password auth + Firestore |
| **Externals** | Gemini 2.5 Flash, HF inference URL, OpenWeather keys |

---

## Key features

- **Disease help from a photo** — Gemini checks that the image looks like a plant, the CNN suggests a class, then Gemini explains care in approachable language.
- **Farm chat** — Agricultural Q&A with recent context; threads saved and browsable from the sidebar.
- **Weather-smart tips** — Up to four suggestions (irrigation, protection, care, pest_control) shaped by your crops and forecast, with sensible fallbacks if the model returns plain text.
- **Crop diary** — Add, edit, and remove crops with caching so spotty signal is less painful.
- **Profile** — Farmer profile fields and language preference hooks (see technical doc).

---

## Screenshots

<p align="center">
  <img src="Frontend/assets/images/images_readme/home.jpeg" alt="Home" width="30%" />
  <img src="Frontend/assets/images/images_readme/chat.jpeg" alt="Chat" width="27%" />
  <img src="Frontend/assets/images/images_readme/manage.jpeg" alt="Crop management" width="28%" />
</p>

---

## Repository layout

`Frontend/` and `Backend/` live **in this single repository** — clone once and work across both.

```
AgriHive/
├── Demo.mp4                  # Walkthrough
├── Frontend/                 # Flutter app
│   ├── lib/
│   ├── assets/
│   └── pubspec.yaml
├── Backend/
│   ├── functions/
│   │   ├── app.py            # Flask app
│   │   ├── requirements.txt
│   │   ├── Procfile / runtime.txt
│   │   └── models/           # plant_disease_model.keras
│   └── docs/
│       └── TECHNICAL DOCUMENTATION.md
└── README.md
```

---

## Tech stack

### Frontend

| Area | Choice |
|------|--------|
| Framework | Flutter · Dart ^3.7.2 |
| Notable packages | `dash_chat_2`, `firebase_core`, `firebase_auth`, `http`, `image_picker`, `geolocator`, `geocoding`, `connectivity_plus`, `shared_preferences`, `intl`, `flutter_screenutil`, `file_picker` |

### Backend

| Area | Choice |
|------|--------|
| Runtime | Python 3.10.12 |
| Stack | Flask 3.x, Flask-CORS, Gunicorn on Render |
| AI / data | `google-generativeai`, `firebase-admin`, `requests`, `python-dotenv` |

Pinned versions: **`Backend/functions/requirements.txt`**.

---

## Infrastructure

- Plant disease detection (custom 13-class model on Hugging Face + Gemini explanations)
- Weather-based and daily suggestions
- Agricultural chatbot
- Crop CRUD and chat persistence
- Farmer profile read/write

---

## API overview

**Base URLs:** `http://localhost:5000` · `https://agrihive-server91.onrender.com`

| Area | Routes |
|------|--------|
| Health | `GET /`, `GET /health` |
| Weather | `GET /weather?lat=&lon=` |
| Chat / vision | `POST /chat`, `POST /analyze_image` |
| Crops | `POST /addCrop`, `GET /getCrops`, `PUT /updateCrop`, `DELETE /deleteCrop` |
| Suggestions | `GET /getSuggestions`, `GET /getDailySuggestion` |
| Chat history | `GET /getChats`, `GET /getChat`, `DELETE /deleteAllChats` |
| Profile | `GET /get_farmer_profile`, `POST /update_farmer_profile` |

---

## API usage examples

### Add crops

```http
POST /addCrop
Content-Type: application/json

{
  "user_id": "<firebase_uid>",
  "cropData": [
    {
      "name": "Tomato",
      "type": "Vegetable",
      "area": "2 acres",
      "sowedDate": "2024-01-15"
    }
  ]
}
```

### Disease check (multipart)

```http
POST /analyze_image
Content-Type: multipart/form-data

image: <file>
user_id: <firebase_uid>
chat_id: <optional>
```

### Weather-aware suggestions

```http
GET /getSuggestions?userId=<firebase_uid>&lat=27.1767&lon=78.0081
```

### Chat message

```http
POST /chat
Content-Type: application/json

{
  "user_id": "<firebase_uid>",
  "message": "How should I treat tomato blight?",
  "chat_id": "<optional>"
}
```

---

## Example responses

Successful crop add (shape may vary slightly per release):

```json
{
  "message": "Crop(s) added successfully",
  "userId": "<firebase_uid>",
  "cropsAdded": [
    {
      "cropId": "<uuid>",
      "data": {
        "name": "Tomato",
        "type": "Vegetable",
        "area": "2 acres",
        "sowedDate": "2024-01-15",
        "timestamp": "2024-01-15T10:30:00"
      }
    }
  ]
}
```

Disease pipeline (see technical doc for exact fields):

```json
{
  "success": true,
  "predicted_label": "Tomato Late Blight",
  "gemini_explanation": "…",
  "chat_id": "<uuid>",
  "user_id": "<firebase_uid>",
  "is_new_chat": true
}
```

Daily suggestion:

```json
{
  "success": true,
  "suggestion": {
    "heading": "Morning farm check",
    "body": "Humidity is high today — scan tomatoes for early blight signs."
  }
}
```

### Firestore shape (high level)

```
users/{userId}/
  crops/{cropId}
  chats/{chatId}
  profile/info
```

Field names and types: **[Backend/docs/TECHNICAL DOCUMENTATION.md](Backend/docs/TECHNICAL%20DOCUMENTATION.md)**.

---

## Getting started

### Prerequisites

- Flutter SDK matching `Frontend/pubspec.yaml`
- Python **3.10+**
- Firebase project (Auth + Firestore)
- Keys: Gemini, OpenWeather, Hugging Face model URL, Firebase service account JSON string for `FIREBASE_KEY`

### Frontend

```bash
git clone https://github.com/yogitaranwa/AgriHive.git
cd AgriHive/Frontend
flutter pub get
flutter run
flutter build web    # then deploy with Firebase CLI if needed
```

Ensure **`firebase_options.dart`** matches your Firebase project.

### Backend

```bash
cd AgriHive/Backend/functions
pip install -r requirements.txt
# Add Backend/functions/.env — never commit secrets
python app.py    # http://localhost:5000
```

```env
GEMINI_API_KEY=
OPENWEATHER_API_KEY=
HF_MODEL_API_URL=
FIREBASE_KEY=
```

---

## Deployment

| Piece | Notes |
|-------|--------|
| **Render (API)** | Install deps from `requirements.txt`; start with Gunicorn per `Procfile`; set env vars in the dashboard |
| **Firebase Hosting** | `flutter build web` from `Frontend`, then `firebase deploy` |

Defaults such as regional fallbacks and timeouts are documented in the technical doc.

---

## Error handling & behaviour

The API validates inputs (including `user_id`), guards image size/type, and surfaces friendly errors while logging detail server-side. The Flutter client checks connectivity, uses cached data when useful, and avoids `setState` after dispose.

---

## Security & privacy

- Never commit **`.env`**, **service account JSON** or production API keys.
- Client sends Firebase Auth UIDs; treat **`google-services.json`** carefully on **public** repos.

---

## Documentation & version

- **[Technical documentation](Backend/docs/TECHNICAL%20DOCUMENTATION.md)** (`Backend/docs/TECHNICAL DOCUMENTATION.md`) — REST routes, Firestore schema, Flutter and Flask architecture, AI/ML pipeline (Gemini, Hugging Face model, weather), caching and deployment notes.
- **App version:** **1.0.0+1**
- **Doc snapshot:** December 2025.

---

## Contributing

Issues and pull requests are welcome: **[GitHub Issues](https://github.com/yogitaranwa/AgriHive/issues)**.

---

## Author

<div align="center">

**[Yogita Kumari](mailto:yogita2004ranwa@gmail.com)** · *B.Tech. CSE, IIIT Manipur (2023–2027)*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/yogita-kumari7)
[![Portfolio](https://img.shields.io/badge/Portfolio-yogitakumari.vercel.app-4285F4?style=flat-square&logo=google-chrome&logoColor=white)](https://yogitakumari.vercel.app)
[![Instagram](https://img.shields.io/badge/Instagram-Art_Gallery-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://www.instagram.com/my_graphites_grit)

</div>

---

<p align="center">
  <sub>Made with devotion🤍 AI assisted advisory for healthier crops and calmer Indian farm days.</sub><br />
  <sub><a href="https://github.com/yogitaranwa">Yogita Kumari</a></sub>
</p>
