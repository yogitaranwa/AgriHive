# AgriHive - Complete Technical Documentation

## Project Overview

**AgriHive** is a full-stack AI-powered agricultural advisory system designed to help Indian farmers with plant disease detection, weather-based crop management, and personalized farming suggestions. The application features a Flutter (Dart) cross-platform mobile frontend, a Python Flask REST API backend, Firebase Authentication & Firestore for user management and data persistence, a custom-trained Keras deep-learning model (13-class plant disease classifier hosted on Hugging Face), and Google Gemini 2.5 Flash for conversational AI and intelligent farming recommendations.

**Live Backend**: https://agrihive-server91.onrender.com  
**GitHub**: https://github.com/yogitaranwa

---

## Architecture Overview

### System Architecture
- **Frontend**: Flutter (Dart) cross-platform mobile app (Android, iOS, Web)
- **Backend**: Python Flask REST API with Flask-CORS, deployed on Render
- **Database**: Firebase Cloud Firestore (NoSQL document database)
- **Authentication**: Firebase Authentication (Email/Password)
- **AI/ML**: Custom Keras CNN model (88 MB, 13-class plant disease detection) hosted on Hugging Face + Google Gemini 2.5 Flash for NLP
- **Weather**: OpenWeatherMap API (current + 5-day/3-hour forecast)
- **Hosting**: Render (backend), Firebase Hosting (frontend config)

### Communication Flow
```
User → Flutter App (Dart)
           ↓
    Firebase Auth (login/signup)
           ↓
    HTTP REST calls (http package)
           ↓
    Flask API (Python, Render)
     ↙       ↓        ↘
Firestore   Gemini    OpenWeather
  (DB)      (AI)       (Weather)
             ↓
    Hugging Face Model
    (Disease Detection)
```

### Request-Response Pipeline
```
Flutter Client
  → SharedPreferences cache check
    → (cache miss) → HTTP GET/POST to Flask backend
      → Flask validates user_id
      → Flask calls external APIs (Gemini / OpenWeather / HF Model)
      → Flask reads/writes Firestore
      → Flask returns JSON response
    → Flutter parses JSON
  → Flutter caches response in SharedPreferences
  → Flutter updates UI via setState
```

---

## Technology Stack

### Backend Technologies
| Technology | Version | Purpose |
|------------|---------|---------|
| **Python** | 3.10.12 | Runtime environment |
| **Flask** | 3.1.1 | Web framework, REST API |
| **Flask-CORS** | 6.0.0 | Cross-origin resource sharing |
| **Firebase Admin SDK** | 6.9.0 | Firestore database access, server-side Firebase |
| **Google Generative AI** | 0.4.1 | Gemini 2.5 Flash integration for chat, suggestions, disease explanations |
| **Requests** | 2.32.3 | HTTP client for external API calls (OpenWeather, HF Model) |
| **python-dotenv** | 1.0.1 | Environment variable management |
| **Gunicorn** | Latest | WSGI HTTP server for production deployment |
| **Custom Keras Model** | - | 88 MB CNN model, 13-class plant disease classification (hosted on Hugging Face) |

### Frontend Technologies
| Technology | Version | Purpose |
|------------|---------|---------|
| **Flutter** | 3.7.2+ | Cross-platform UI framework (Android, iOS, Web) |
| **Dart** | 3.7.2+ | Programming language |
| **Firebase Core** | 2.27.0 | Firebase initialization |
| **Firebase Auth** | 4.17.8 | Email/password authentication |
| **dash_chat_2** | 0.0.19 | Chat UI component (DashChat) |
| **http** | 0.13.6 | HTTP client for REST API calls |
| **http_parser** | 4.1.2 | MIME type parsing for multipart uploads |
| **image_picker** | 1.0.4 | Camera/gallery image selection |
| **geolocator** | 10.1.0 | GPS location services |
| **geocoding** | 3.0.0 | Reverse geocoding (coordinates → city name) |
| **connectivity_plus** | 5.0.2 | Network connectivity detection |
| **shared_preferences** | 2.2.2 | Local key-value storage (caching) |
| **intl** | 0.18.1 | Date formatting and internationalization |
| **flutter_screenutil** | 5.9.0 | Responsive UI scaling |
| **file_picker** | 8.0.0+1 | File selection utility |

### External APIs
| API | Purpose | Auth Method |
|-----|---------|-------------|
| **Google Gemini 2.5 Flash** | AI chat, farming suggestions, disease explanations | API Key |
| **OpenWeatherMap** | Current weather + 5-day forecast (3-hour intervals) | API Key |
| **Hugging Face Inference API** | Custom plant disease detection model endpoint | API URL |
| **Firebase Firestore** | NoSQL document database for all user data | Service Account JSON |
| **Firebase Auth** | Email/password authentication | Firebase SDK |

---

## Database Schema (Firestore)

### Firestore Collection Structure
```
users/
  {userId}/                         ← Firebase Auth UID
    ├── crops/
    │     {cropId}/                  ← UUID, auto-generated
    │       ├── name: string         ← Crop name (e.g., "Tomato", "Wheat")
    │       ├── type: string         ← Crop category (e.g., "Vegetable")
    │       ├── area: string         ← Cultivation area (e.g., "2 acres")
    │       ├── sowedDate: string     ← Sowing date in "YYYY-MM-DD" format
    │       └── timestamp: string    ← ISO 8601 creation timestamp
    │
    ├── chats/
    │     {chatId}/                  ← UUID, auto-generated
    │       ├── createdAt: datetime   ← Firestore Timestamp
    │       ├── updatedAt: datetime   ← Last activity timestamp
    │       ├── lastMessage: string   ← Most recent message text (for preview)
    │       └── messages: array       ← Array of message objects:
    │             [{
    │               sender: "user" | "bot",
    │               message: string,
    │               timestamp: datetime,
    │               type: string      ← "image" | "analysis" | "error" (optional)
    │             }]
    │
    └── profile/
          info/                      ← Single document per user
            ├── name: string         ← Full name
            ├── phone: string        ← Phone number
            ├── location: string     ← City/region
            ├── language: string     ← Preferred language (e.g., "English", "Hindi")
            └── profilePhoto: string ← Profile photo URL (optional)
```

**Key Features**:
- User ID is the Firebase Auth UID — no separate user creation endpoint needed
- Crops, chats, and profile are subcollections under each user document
- Chat messages stored as arrays within chat documents for efficient single-read loading
- `lastMessage` field enables chat list preview without loading full message arrays
- `sowedDate` stored as string for cross-timezone consistency
- UUID-based crop and chat IDs prevent enumeration attacks
- `lastActive` timestamp updated on every API call via `update_user_activity()`

---

## Authentication & Authorization

### Authentication Flow
1. **Signup**: User registers via Flutter → Firebase Auth `createUserWithEmailAndPassword()` → Auth UID assigned → Profile setup screen
2. **Login**: Email + password → Firebase Auth `signInWithEmailAndPassword()` → Auth state stream updates → Navigation to main app
3. **Auth State**: `StreamBuilder<User?>` listens to `authStateChanges` → Automatic login persistence
4. **Logout**: Firebase Auth `signOut()` → SharedPreferences cleared → Navigate to login

### Firebase Auth Implementation (Frontend)
```dart
// AuthService (services/auth_service.dart)
class AuthService {
  final FirebaseAuth _auth = FirebaseAuth.instance;
  
  User? get currentUser => _auth.currentUser;
  Stream<User?> get authStateChanges => _auth.authStateChanges();
  String? get currentUserId => _auth.currentUser?.uid;
  
  Future<User?> signInWithEmailAndPassword(String email, String password) async {
    UserCredential result = await _auth.signInWithEmailAndPassword(
      email: email, password: password,
    );
    return result.user;
  }
  
  Future<User?> registerWithEmailAndPassword(String email, String password) async {
    UserCredential result = await _auth.createUserWithEmailAndPassword(
      email: email, password: password,
    );
    return result.user;
  }
}
```

### Auth State Wrapper (main.dart)
```dart
class AuthWrapper extends StatelessWidget {
  Widget build(BuildContext context) {
    return StreamBuilder<User?>(
      stream: _authService.authStateChanges,
      builder: (context, snapshot) {
        if (snapshot.hasData && snapshot.data != null) {
          return AgriHiveNavWrapper(userId: snapshot.data!.uid);
        } else {
          return LoginScreen();
        }
      },
    );
  }
}
```

### Authorization Model
- **Backend Validation**: Every API endpoint validates `user_id` via `validate_user_id()` — rejects `null`, empty, `'null'`, `'undefined'`
- **User Isolation**: Firestore path structure `users/{userId}/crops/...` enforces data isolation
- **No JWT on Backend**: Backend trusts the Firebase Auth UID passed from the client (user_id field). Client-side Firebase Auth SDK handles token management
- **Activity Tracking**: Every API call updates `lastActive` timestamp via `update_user_activity(user_id)`

---

## API Endpoints

### Base URLs
- **Local**: `http://localhost:5000`
- **Production**: `https://agrihive-server91.onrender.com`

### System Health Routes
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/` | API info page with all available endpoints | No |
| GET | `/health` | Health check with timestamp and API status | No |

### Weather Routes
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/weather?lat={lat}&lon={lon}` | Get current weather + 8-slot 3-hour forecast | No |

### Chat & AI Analysis Routes
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/chat` | Send text message to Gemini-powered agricultural chatbot | Yes (user_id) |
| POST | `/analyze_image` | Upload plant image → crop validation → HF model disease detection → Gemini explanation | Yes (user_id) |

### Crop Management Routes (CRUD)
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/addCrop` | Add one or multiple crops (batch support) | Yes (user_id) |
| GET | `/getCrops?userId={id}` | Get all crops for a user | Yes (userId) |
| PUT | `/updateCrop` | Update existing crop by cropId | Yes (user_id) |
| DELETE | `/deleteCrop` | Delete crop by cropId (JSON body or query params) | Yes (userId) |

### AI Suggestion Routes
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/getSuggestions?userId={id}&lat={lat}&lon={lon}` | Generate 4 weather-based farming suggestions via Gemini | Yes (userId) |
| GET | `/getDailySuggestion?userId={id}&lat={lat}&lon={lon}` | Generate single daily tip via Gemini | Yes (userId) |

### Chat History Routes
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/getChats?userId={id}` | Get all chat metadata (ordered by createdAt DESC) | Yes (userId) |
| GET | `/getChat?userId={id}&chatId={id}` | Get full conversation for a specific chat | Yes (userId, chatId) |
| DELETE | `/deleteAllChats` | Delete all chat history for a user | Yes (userId in body) |

### User Profile Routes
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/get_farmer_profile?userId={id}&field={field}` | Get full profile or specific field | Yes (userId) |
| POST | `/update_farmer_profile` | Create or update profile fields | Yes (userId) |

---

## AI/ML Pipeline — Plant Disease Detection

### Architecture
The disease detection system uses a **two-stage pipeline**:

```
Image Upload (Flutter)
       ↓
  Stage 1: Crop Validation (Gemini 2.5 Flash)
    → "Is this a crop/plant image? Reply 'crop' or 'not crop'"
    → If 'not crop' → Return error: "Not a crop image"
       ↓
  Stage 2: Disease Classification (Custom Keras Model on Hugging Face)
    → Send image to HF_MODEL_API_URL/predict
    → Returns: { disease: "Tomato Late Blight", confidence: 0.89 }
       ↓
  Stage 3: Expert Explanation (Gemini 2.5 Flash)
    → Prompt: "A plant has been detected with {disease}. Explain..."
    → Returns: Treatment advice, prevention tips, care instructions
       ↓
  Combined Response → Saved to Firestore chat → Returned to client
```

### Custom Keras Model Details
- **File**: `models/plant_disease_model.keras` (88 MB)
- **Architecture**: CNN (Convolutional Neural Network)
- **Classes**: 13 plant disease categories
- **Hosting**: Hugging Face Inference API
- **Input**: Plant/crop images via multipart file upload
- **Output**: Disease label + confidence score
- **Supported Actions**: Real-time classification from uploaded plant photos

### Gemini AI Integration Points
| Feature | Model | Prompt Strategy |
|---------|-------|-----------------|
| **Agricultural Chatbot** | `gemini-2.5-flash` | System prompt: "friendly agricultural medical assistant" + last 5 chat messages as context |
| **Crop Image Validation** | `gemini-2.5-flash` | Binary classification: "Is this a crop? Reply 'crop' or 'not crop'" using image part |
| **Disease Explanation** | `gemini-2.5-flash` | Given predicted disease label → explain condition, treatment, prevention |
| **4 Farming Suggestions** | `gemini-2.5-flash` | Given crops (name, type, days_old) + weather data → return 4 JSON-structured suggestions with category/crop/priority/text |
| **Daily Suggestion** | `gemini-2.5-flash` | Given crop names + weather → return single JSON object with heading + body |

### Suggestion Generation Algorithm
```python
# Farming Suggestions with Gemini (app.py)
def generate_farming_suggestions_with_gemini(crops, weather_data):
    # Build context: crop info (name, type, days_old) + weather (temp, humidity, forecast)
    prompt = """
    Provide exactly 4 suggestions. Each with:
    - "text": actionable advice
    - "category": one of ["irrigation", "protection", "care", "pest_control"]
    - "crop": specific crop name
    - "priority": one of ["high", "medium", "low"]
    """
    response = genai.GenerativeModel('gemini-2.5-flash').generate_content(prompt)
    # Parse JSON, fallback to text parsing, then to rule-based fallback
```

### Fallback Strategy (Triple-layer)
1. **Primary**: Gemini JSON response → parse structured suggestions
2. **Secondary**: Gemini text response → regex-based text-to-suggestion parser (`parse_text_suggestions()`)
3. **Tertiary**: Rule-based fallback (`generate_fallback_suggestions()`) using temperature/humidity thresholds:
   - Temp > 30°C → shade/water protection suggestion
   - Humidity > 80% → fungal disease warning
   - Days > 60 → harvest readiness suggestion
   - Default → fertilizer monitoring suggestion

---

## Weather System

### Backend Weather Integration
```python
def get_weather_data(lat, lon):
    # Current weather: api.openweathermap.org/data/2.5/weather
    # 5-day forecast: api.openweathermap.org/data/2.5/forecast
    # Returns 8 forecast slots (3-hour intervals = 24 hours)
    return {
        'current': {
            'temperature', 'humidity', 'description',
            'wind_speed', 'pressure', 'feels_like'
        },
        'forecast': [
            { 'date', 'temp', 'humidity', 'description', 'rain' }
        ]
    }
```

### Frontend Weather Service (weather_service.dart)
The `WeatherService` implements a sophisticated **3-tier caching** system:

```
Tier 1: In-memory cache (fastest, session-scoped)
  ↓ (miss)
Tier 2: SharedPreferences persistent cache (1-hour TTL)
  ↓ (miss or expired)
Tier 3: HTTP fetch from Flask API → OpenWeather
  ↓ (failure)
Tier 4: Dummy data generation (offline fallback)
```

**Cache Invalidation Logic**:
- Time-based: 1-hour expiry (`cacheExpiryHours = 1`)
- Location-based: Haversine distance > 1 km triggers re-fetch
- Manual: `clearCache()` method + `forceRefresh` parameter

### Reverse Geocoding
```dart
// After fetching weather, resolve coordinates to city name
List<Placemark> placemarks = await placemarkFromCoordinates(lat, lon);
weatherData['location'] = place.locality ?? place.subAdministrativeArea ?? 'Unknown';
```

### Fallback Location Detection
Hardcoded coordinate ranges for 9 major Indian cities (Delhi, Mumbai, Bangalore, Agra, Kolkata, Chennai, Hyderabad, Pune, Ahmedabad) + regional fallbacks (Northern/Central/Southern India).

---

## Frontend Architecture

### Navigation Structure
```
main.dart → MyApp → AuthWrapper
  ├── LoginScreen (unauthenticated)
  │     └── SignupScreen
  └── AgriHiveNavWrapper (authenticated)
        ├── [0] HomePage          ← Home tab (weather + suggestions)
        ├── [1] PlantationManagementPage  ← Manage tab (CRUD crops)
        ├── [FAB] ChatPage        ← Floating Action Button (AI chat)
        ├── [3] IoTPage           ← IoT tab (placeholder)
        └── [4] ProfilePage       ← Profile tab (settings)
```

### Bottom Navigation Bar
- **4 tabs** + **1 center FAB** (docked)
- Custom `BottomAppBar` with `CircularNotchedRectangle`
- FAB navigates to ChatPage via `Navigator.push` (modal navigation)
- Color scheme: Dark green bar (`#1B4332`) with active green highlight (`#78FFA5`)

### Web Emulation
When running on web (`kIsWeb == true`), the app wraps in a phone-frame container:
- Max width: 375px, max height: 800px
- Rounded corners (35px radius)
- Black bezel border (7px) with drop shadow

### Component Hierarchy

#### Page Components
- **HomePage**: Weather card + 4 AI-generated farming suggestion cards with animations
- **PlantationManagementPage**: Crop CRUD list + daily AI suggestion + add crop dialog
- **ChatPage**: DashChat 2 interface + image upload + chat history sidebar
- **ProfilePage**: SliverAppBar profile header + settings menu + edit/notifications/language/logout dialogs
- **LoginScreen**: Glassmorphic login form with gradient AgriHive branding
- **SignupScreen**: Glassmorphic signup form with confirm password validation

#### Shared Components
- **WeatherCard** (`weather/weather_card.dart`): Animated glassmorphic weather display with slide/fade/scale/rotation animations
- **ChatHistorySidebar** (`chat_history_sidebar.dart`): Slide-in right panel with chat list + clear history
- **GetStartedScreen** (`get_started.dart`): Onboarding splash with "Grow more, worry less" tagline

### State Management Approach
| Scope | Method | Used For |
|-------|--------|----------|
| **Widget-local** | `setState()` | All UI state (loading, data, errors) |
| **Persistent** | `SharedPreferences` | Cache (weather, suggestions, crops, chat, user name) |
| **Auth state** | `StreamBuilder<User?>` | Firebase Auth session management |
| **Static memory** | Static class variables | In-memory crop cache (`CropCache`), animation-once flags |

### Caching Architecture

#### CropCache (management.dart)
```dart
class CropCache {
  static final Map<String, List<Crop>> _memoryCache = {};    // L1: RAM
  static final Map<String, bool> _isLoaded = {};
  // SharedPreferences storage with timestamps                // L2: Disk
  
  // Full CRUD cache operations:
  static Future<void> setCachedCrops(userId, crops)
  static Future<void> addCropToCache(userId, crop)
  static Future<void> removeCropFromCache(userId, cropId)
  static Future<void> updateCropInCache(userId, cropId, updatedCrop)
  static Future<void> forceRefresh(userId)  // Clear all + re-fetch
}
```

#### Home Page Cache (_CacheService)
```dart
class _CacheService {
  // Cached keys: weather_data, suggestions, user_name
  // Each with timestamp tracking for TTL validation
  // Cache valid duration: 5 minutes (for suggestions/user)
  // Weather: delegated to WeatherService (1 hour)
}
```

#### Chat Cache (chatpage.dart)
```dart
// Per-user, per-chat caching with 24-hour expiry
static const String _currentChatMessagesKey = 'current_chat_messages_';
static const Duration _cacheExpiry = Duration(hours: 24);
// Serializes/deserializes ChatMessage objects to/from JSON
```

---

## Key Features Implementation

### 1. AI Plant Disease Detection (Two-Stage Pipeline)
- **Trigger**: User uploads image via camera/gallery in ChatPage
- **Stage 1**: Gemini validates image is a crop/plant (binary classification)
- **Stage 2**: Custom Keras model (HF) predicts disease class + confidence
- **Stage 3**: Gemini generates treatment/prevention explanation
- **Storage**: Full conversation saved to Firestore chat subcollection
- **Display**: Formatted response with prediction label + explanation in chat bubble

### 2. Weather-Based Farming Suggestions (Gemini AI)
- **Trigger**: HomePage loads or user pulls-to-refresh
- **Process**: Fetch user's crops from Firestore → Fetch weather from OpenWeather → Send both to Gemini → Generate 4 category-specific suggestions
- **Categories**: irrigation, protection, care, pest_control
- **Persistence**: Cached in SharedPreferences (5-min TTL)
- **Visualization**: 4 color-coded cards with category icons, crop name, priority level

### 3. Agricultural Chatbot (Gemini 2.5 Flash)
- **Context Window**: Last 5 messages from chat history fed as context
- **System Prompt**: "Friendly agricultural medical assistant" with health-query guardrail
- **Chat Persistence**: Every message pair (user + bot) saved to Firestore
- **New Chat Detection**: `is_new_chat` flag triggers new Firestore document creation
- **Offline Handling**: Connectivity check before every send; SnackBar error feedback

### 4. Crop Management (Full CRUD)
- **Add**: Batch crop addition with validation (name, area, date)
- **Read**: All crops listed with glassmorphic cards + backdrop blur
- **Update**: Long-press → dialog with pre-filled fields
- **Delete**: Confirmation dialog with immediate cache + UI update
- **Offline**: Falls back to cached data with "Showing cached data (Offline)" indicator

### 5. Daily AI Suggestion
- **Trigger**: PlantationManagementPage loads
- **Process**: Fetch crops → Fetch weather → Single Gemini call → heading + body format
- **Fallback**: If Gemini fails, random crop + temperature-based suggestion
- **Display**: Green-bordered suggestion box on management page

### 6. Real-Time Weather
- **Location**: GPS via Geolocator → fallback to default (Agra: 27.1767, 78.0081)
- **Data**: Temperature, feels_like, humidity, wind_speed, pressure, 24-hour forecast
- **Display**: Glassmorphic WeatherCard with emoji-based weather icons, staggered animations
- **Caching**: Triple-tier (memory → SharedPreferences → API → dummy data)

### 7. User Profile Management
- **Create**: Auto-creates on first profile update (upsert pattern)
- **Read**: GET with optional `field` parameter for single-field retrieval
- **Update**: POST with partial updates (merge behavior)
- **Default Fields**: name, phone, location, language, profilePhoto
- **Caching**: 30-minute in-memory cache with force-refresh on pull-down

### 8. Chat History Management
- **List**: All chats ordered by `createdAt` DESC with preview
- **Load**: On-demand chat loading from backend (not pre-loaded)
- **Clear**: Delete all chats with batch Firestore deletion
- **Sidebar**: Animated slide-in panel with chat tiles, timestamps, message counts

---

## Security Measures

### Authentication Security
- Firebase Auth handles password hashing, rate limiting, brute-force protection
- Auth state persisted via Firebase SDK (no manual token storage)
- AuthWrapper guards all protected pages with StreamBuilder
- Password minimum: 6 characters (frontend validation)
- Error message mapping for Firebase Auth exceptions (user-not-found, wrong-password, etc.)

### Backend Security
- `validate_user_id()` on every endpoint — rejects null, empty, 'null', 'undefined'
- User activity tracking (lastActive timestamp) for audit trail
- Firestore path-based access control (users/{userId}/...)
- CORS enabled via Flask-CORS (cross-origin requests allowed)
- Environment variables via dotenv (API keys never in code)
- Firebase service account key stored as environment variable, not file

### Input Validation
- Crop data list validation (`isinstance(crop_data_list, list)`)
- Image file validation (exists, size < 5 MB, MIME type check)
- Image crop validation (Gemini binary classifier before disease detection)
- Latitude/longitude type validation on weather endpoints
- Email format validation on frontend (contains '@')
- Password confirmation match validation on signup

### API Security
- Request timeouts: 10s (weather), 30s (API calls), 60s (suggestions), 90s (image upload)
- Error message sanitization (generic messages to client, detailed logs to server)
- No stack traces exposed in API responses

### Data Security
- Firebase Auth UIDs used as database keys (not user-generated)
- UUID-based crop and chat IDs (prevent enumeration)
- SharedPreferences cache cleared on logout

---

## Project Structure

### Backend (`/Backend/functions`)
```
Backend/
├── functions/
│   ├── app.py                    # Main Flask application (1112 lines)
│   │   ├── Configuration & Init  # Firebase, Gemini, OpenWeather setup
│   │   ├── Utility Functions     # validate_user_id, update_user_activity, call_hf_model_api
│   │   ├── AI Functions          # generate_farming_suggestions_with_gemini,
│   │   │                         # generate_daily_suggestion_with_gemini,
│   │   │                         # parse_text_suggestions, generate_fallback_suggestions
│   │   ├── Weather Function      # get_weather_data
│   │   ├── /weather endpoint     # GET weather data
│   │   ├── /chat endpoint        # POST chat message
│   │   ├── /analyze_image        # POST image analysis (2-stage pipeline)
│   │   ├── Crop CRUD endpoints   # /addCrop, /getCrops, /updateCrop, /deleteCrop
│   │   ├── Suggestion endpoints  # /getSuggestions, /getDailySuggestion
│   │   ├── Chat History          # /getChats, /getChat, /deleteAllChats
│   │   ├── Profile endpoints     # /get_farmer_profile, /update_farmer_profile
│   │   └── Health endpoints      # /, /health
│   │
│   ├── models/
│   │   └── plant_disease_model.keras  # 88 MB custom CNN model (13 classes)
│   ├── requirements.txt          # Python dependencies
│   ├── runtime.txt               # python-3.10.12
│   ├── Procfile                  # Gunicorn deployment config
│   └── tempCodeRunnerFile.py     # Dev temp file
│
├── .firebaserc                   # Firebase project alias
├── firebase.json                 # Firebase hosting config
├── .gitignore
└── Readme.md                     # Backend API documentation
```

### Frontend (`/Frontend/lib`)
```
Frontend/
├── lib/
│   ├── main.dart                 # App entry, AuthWrapper, navigation, IoTPage placeholder
│   ├── home.dart                 # HomePage with weather card + 4 AI suggestion cards
│   │   ├── Suggestion model      # Data class for farming suggestions
│   │   ├── _Constants            # Cache durations, API timeout, category configs
│   │   ├── _CacheService         # SharedPreferences get/set/timestamp utilities
│   │   ├── _SuggestionsService   # Fetch/parse/mock suggestions from backend
│   │   ├── _UserService          # Fetch user name from backend
│   │   └── UI Widgets            # Background, CurvedHeader, Greeting, ProfileIcon, BodyContent
│   │
│   ├── chatpage.dart             # AI chat with DashChat 2, image upload, chat history
│   │   ├── Message handling      # Text send, image send, bot response formatting
│   │   ├── Cache management      # Serialize/deserialize chat messages
│   │   ├── Backend loading       # Load specific chat from API
│   │   └── Sidebar integration   # ChatHistorySidebarContainer toggle
│   │
│   ├── chat_history_sidebar.dart # Slide-in chat history panel
│   │   ├── ChatHistoryItem       # Data model
│   │   ├── fetchChatHistory()    # API service function
│   │   ├── deleteAllChatsApi()   # API service function
│   │   ├── ChatHistorySidebar    # Stateless UI widget
│   │   └── ChatHistorySidebarContainer  # Stateful wrapper with state management
│   │
│   ├── management.dart           # Crop management CRUD page
│   │   ├── Crop model            # Data class for crop data
│   │   ├── CropCache             # 2-tier cache (memory + SharedPreferences)
│   │   ├── CRUD operations       # addCropsToDatabase, updateCropInDatabase, deleteCropFromDatabase
│   │   ├── Daily suggestion      # fetchDailySuggestion from Gemini
│   │   └── UI                    # Glass-morphic crop cards with backdrop blur
│   │
│   ├── profile_page.dart         # User profile with SliverAppBar
│   │   ├── Profile loading       # In-memory cache (30-min TTL)
│   │   ├── Profile update        # POST API with optimistic UI update
│   │   ├── Photo upload          # Multipart file upload
│   │   ├── Settings              # Notifications, Language, Logout, About, Privacy
│   │   └── Multi-language ready  # English, Hindi, Marathi, Gujarati, Tamil options
│   │
│   ├── get_started.dart          # Onboarding/splash screen
│   │
│   ├── firebase_options.dart     # Auto-generated Firebase config
│   │
│   ├── screens/
│   │   ├── login_screen.dart     # Email/password login with glassmorphic UI
│   │   ├── signup_screen.dart    # Registration with password confirmation
│   │   └── save_profile.dart     # First-time profile completion form
│   │
│   ├── services/
│   │   └── auth_service.dart     # Firebase Auth wrapper (sign in, register, sign out, error mapping)
│   │
│   └── weather/
│       ├── weather_service.dart  # 3-tier weather caching + Haversine distance + reverse geocoding
│       └── weather_card.dart     # Animated glassmorphic weather display widget
│
├── assets/
│   ├── images/                   # App backgrounds, icons, splash images
│   └── fonts/
│       └── lufga/                # Custom Lufga font family (9 weights × 2 styles = 18 font files)
│
├── pubspec.yaml                  # Flutter dependencies + asset declarations + font config
├── pubspec.lock                  # Locked dependency versions
├── analysis_options.yaml         # Dart lint rules
├── firebase.json                 # Firebase Hosting config with web rewrites
├── .firebaserc                   # Firebase project alias
├── android/                      # Android platform config
├── ios/                          # iOS platform config
├── web/                          # Web platform config
├── linux/                        # Linux platform config
├── macos/                        # macOS platform config
├── windows/                      # Windows platform config
└── test/                         # Test directory
```

---

## Environment Variables

### Backend (.env)
```bash
GEMINI_API_KEY=your_gemini_api_key              # Google Gemini 2.5 Flash API key
OPENWEATHER_API_KEY=your_openweather_api_key    # OpenWeatherMap API key
HF_MODEL_API_URL=https://your-hf-endpoint       # Hugging Face custom model API URL
FIREBASE_KEY='{"type":"service_account",...}'    # Firebase service account JSON (stringified)
```

### Frontend
```dart
// Firebase config embedded in firebase_options.dart (auto-generated by FlutterFire CLI)
// Backend URL hardcoded: https://agrihive-server91.onrender.com
```

---

## Development Workflow

### Backend Setup
```bash
cd Backend/functions
pip install -r requirements.txt
# Create .env file with required API keys
python app.py  # Starts Flask dev server on http://localhost:5000
```

### Frontend Setup
```bash
cd Frontend
flutter pub get
# Ensure Firebase project configured (firebase_options.dart)
flutter run  # Starts on connected device/emulator
flutter run -d chrome  # Run on web with phone emulator frame
```

### Production Deployment

#### Backend (Render)
- **Platform**: Render.com
- **Build Command**: `pip install -r requirements.txt`
- **Start Command**: `gunicorn app:app` (via Procfile)
- **Runtime**: Python 3.10.12
- **Environment**: All API keys set in Render dashboard
- **Auto-deploy**: Connected to GitHub main branch

#### Frontend (Firebase Hosting)
- **Platform**: Firebase Hosting
- **Build**: `flutter build web`
- **Deploy**: `firebase deploy`
- **Config**: Web rewrites configured in `firebase.json`

---

## Build & Deployment

### Backend Deployment
```bash
# Procfile
web: python app.py

# Production runs via Gunicorn on Render
# Health check: GET /health
# Auto-deploy on git push to main
```

### Frontend Deployment
```bash
flutter build apk         # Android APK
flutter build ios          # iOS build
flutter build web          # Web build (served via Firebase Hosting)
```

### Current Deployment
- **Backend**: Render (https://agrihive-server91.onrender.com)
- **Database**: Firebase Cloud Firestore
- **Auth**: Firebase Authentication
- **ML Model**: Hugging Face Inference API

---

## Testing Considerations

### Backend Testing
- **Endpoint Testing**: All 14 REST endpoints testable via curl/Postman
- **Image Validation**: Crop vs non-crop image classification accuracy
- **Gemini Fallback**: Test JSON parse failure → text parsing → rule-based fallback chain
- **Weather API**: Test with valid/invalid coordinates, API key failure
- **Firestore**: Test CRUD operations, non-existent user IDs, empty collections
- **Error Scenarios**: Invalid user_id, missing required fields, timeout handling

### Frontend Testing
- **Auth Flow**: Login, signup, logout, auth state persistence
- **Cache Layer**: Cache hit/miss, TTL expiration, cache invalidation
- **Offline Mode**: Connectivity check, cached data display, error messages
- **Image Upload**: Camera/gallery selection, file size validation, timeout handling
- **Navigation**: Tab switching, FAB chat navigation, back navigation

### Stress Test Scenarios
- Concurrent API requests from multiple users
- Large chat histories (100+ messages)
- Rapid crop add/delete operations (cache consistency)
- Network interruption during image upload
- Expired API keys (Gemini, OpenWeather, HF)
- Firestore quota limits
- Render cold start delays (~30 seconds on free tier)

---

## Data Flow Examples

### Creating a Crop
```
User fills Add Crop dialog →
Frontend validates (name, area, date not empty) →
POST /addCrop with JSON body { userId, cropData: [{ name, area, plantedDate }] } →
Flask validates user_id →
Flask generates UUID for cropId →
Flask sets timestamp →
Flask writes to Firestore: users/{userId}/crops/{cropId} →
Flask returns success with cropsAdded array →
Frontend calls refreshCrops() → CropCache.forceRefresh() →
Frontend re-fetches from API →
CropCache updates memory + SharedPreferences →
UI re-renders crop list
```

### Plant Disease Detection
```
User taps camera icon in ChatPage →
ImagePicker opens gallery (quality: 70%, max: 800x800) →
File validation (exists, < 5 MB) →
Connectivity check (ConnectivityResult) →
User message added to chat: "🖼️ Image sent" →
Bot placeholder: "🔍 Analyzing image..." →
MultipartRequest POST /analyze_image →
  ├── Flask receives image file →
  ├── Stage 1: Gemini validates "crop" or "not crop" →
  │     └── If "not crop": Return error, save to chat →
  ├── Stage 2: Forward image to HF model API →
  │     └── Returns predicted_label (e.g., "Tomato Late Blight") →
  ├── Stage 3: Gemini explains disease + treatment →
  ├── Save to Firestore chat (user_message + bot_analysis) →
  └── Return { predicted_label, gemini_explanation, chat_id } →
Frontend formats response: "🎯 Prediction: TOMATO LATE BLIGHT" + explanation →
Chat message updated in-place →
Cache updated for current chat →
```

### Weather + Suggestions Flow
```
HomePage initState() →
_loadAllData() runs in parallel:
  ├── _loadUserName():
  │     L1: SharedPreferences cache check (5-min TTL) →
  │     L2: GET /get_farmer_profile?userId=X&field=name →
  │     → Update userName state
  │
  ├── _loadWeatherData():
  │     L1: SharedPreferences cache check (1-hour TTL + 1km radius) →
  │     L2: WeatherService.getWeather() →
  │           L2a: In-memory cache check →
  │           L2b: SharedPreferences persistent cache →
  │           L2c: GET /weather?lat=X&lon=Y →
  │           L2d: Reverse geocoding (lat,lon → city name) →
  │     L3: Dummy data fallback (if API fails) →
  │     → Update weatherData state
  │
  └── _loadSuggestionsData():
        L1: SharedPreferences cache check (5-min TTL) →
        L2: GET /getSuggestions?userId=X →
              Flask fetches crops from Firestore →
              Flask calculates days_old per crop →
              Flask fetches weather from OpenWeather →
              Gemini generates 4 structured suggestions →
        L3: Mock suggestions fallback →
        → Update suggestions + suggestionsByCategory state
```

---

## UI/UX Design System

### Typography
- **Primary Font**: Lufga (custom, 18 font files: 9 weights × regular + italic)
- **Weights Used**: 100 (Thin) through 900 (Black)
- **Applied Via**: `ThemeData(fontFamily: 'lufga')` in MaterialApp

### Color Palette
| Element | Color | Hex |
|---------|-------|-----|
| Primary Green | Deep Forest | `#4B9834` |
| Dark Green (NavBar) | Charleston | `#1B4332` |
| Active Highlight | Mint | `#78FFA5` |
| Gold Accent (Login) | Pale Gold | `#FFE398` / `#FFE19B` |
| Suggestion Border | Amber | `#E6A919` |
| Card Background | Black 20% opacity | `rgba(0,0,0,0.2)` |
| Weather Card | Glass (white 15% opacity) | `rgba(255,255,255,0.15)` |

### Design Patterns
- **Glassmorphism**: Extensively used — BackdropFilter + blur + semi-transparent backgrounds on weather cards, crop cards, login forms, suggestion cards
- **Custom Clipping**: Bottom curve clipper on home page header (`_BottomCurveClipper` with quadratic Bézier)
- **Animations**: SlideTransition, FadeTransition, ScaleTransition, TweenAnimationBuilder for staggered entrance effects
- **One-time Animations**: Static `_hasAnimatedOnce` flags prevent re-animation on tab switch
- **Pull-to-Refresh**: RefreshIndicator on HomePage, PlantationManagementPage, ProfilePage

### Responsive Design
- **Mobile-first**: All layouts designed for phone screens
- **Web Emulation**: Phone frame wrapper (375×800px) when `kIsWeb == true`
- **Adaptive**: `MediaQuery` used for sidebar width calculation

### User Feedback
- **SnackBars**: Floating, rounded, green-themed for success; red for errors
- **Loading States**: CircularProgressIndicator with white/green colors
- **Loading Overlays**: Semi-transparent overlay with spinner during chat loading
- **Toast-style Messages**: SnackBars with floating behavior and rounded shape
- **Confirmation Dialogs**: Delete crop, delete all chats, logout

---

## Error Handling

### Backend
```python
# Every endpoint wrapped in try-except
try:
    # Core logic
    if not validate_user_id(user_id):
        return jsonify({"error": "Valid user_id is required"}), 400
    # ... operations ...
except Exception as e:
    return jsonify({"error": str(e)}), 500

# Specific error codes:
# 400 - Invalid input (missing fields, bad user_id)
# 404 - Resource not found (no crops, no chat, no profile)
# 500 - Server error (API failure, database error)
```

### Frontend
```dart
// HTTP error handling pattern
try {
  final response = await http.get(...).timeout(Duration(seconds: 30));
  if (response.statusCode == 200) {
    // Parse and update state
  } else {
    // Set error message state
  }
} catch (e) {
  // Network error: show cached data or error message
  // Update isOnline = false
}

// Connectivity-first pattern
final connectivityResult = await Connectivity().checkConnectivity();
if (connectivityResult == ConnectivityResult.none) {
  _showSnackBar("No internet connection");
  return;
}
```

### Mounted Check Pattern
```dart
// Critical async safety: check mounted status after every await
if (!mounted) return;  // Before each setState call
```

---

## Performance Optimizations

### Backend
- **Firestore Connection Pooling**: Single `db = firestore.client()` at startup
- **Streaming Queries**: `crops_ref.stream()` for efficient Firestore iteration
- **Limited Context**: Only last 5 messages sent to Gemini (reduces token cost)
- **API Timeouts**: 30s for external API calls, prevents request hanging
- **JSON Response Format**: Structured responses for efficient client parsing

### Frontend
- **Multi-Layer Caching**: Memory → SharedPreferences → API → Fallback (4 tiers)
- **Parallel Loading**: `Future.wait()` for concurrent API calls on page load
- **One-time Animations**: Static flags prevent redundant animation playback
- **Image Optimization**: `imageQuality: 70`, `maxWidth: 800`, `maxHeight: 800` on uploads
- **Lazy Loading**: Chat history loaded on-demand (not pre-fetched)
- **Cache-first UI**: Cached data displayed immediately, fresh data fetched in background
- **Minimal Rebuilds**: Mounted checks prevent setState on disposed widgets

---

## Future Enhancement Possibilities

### Features
- Multi-language UI translation (currently language preference saved but not applied)
- Push notifications for weather alerts and crop advisories
- IoT integration (currently placeholder page)
- Crop yield prediction based on historical data
- Community features for farmers
- Offline-first architecture with sync queue
- Voice-based chat interaction

### Technical
- Rate limiting on Flask API
- Redis caching layer for backend
- WebSocket for real-time notifications
- Comprehensive test suite (unit + integration + E2E)
- CI/CD pipeline (GitHub Actions)
- Performance monitoring (Sentry, Firebase Crashlytics)
- Model retraining pipeline for disease detection
- API versioning

---

## Code Conventions

### Backend (Python)
- **Naming**: snake_case for functions/variables, PascalCase for classes
- **Error Handling**: try-except with descriptive error messages
- **Validation**: Input validation before any DB/API operations
- **Logging**: print() statements with emoji prefixes (✅ ❌ ⚠️ 🌱)
- **Structure**: Single-file monolith (app.py) with logical section comments

### Frontend (Dart)
- **Components**: Stateful/Stateless widgets with `_` prefix for private classes
- **Naming**: PascalCase for widgets, camelCase for functions/variables
- **State**: setState() for all widget-local state management
- **Async**: async/await throughout, with mounted checks
- **Caching**: Service classes with static methods for cache operations
- **Constants**: Private `_Constants` class with static final values
- **Font**: Lufga applied globally via ThemeData + per-widget `fontFamily: 'lufga'`

---

## Key Dependencies Explained

### Backend
- **Flask**: Lightweight Python web framework for REST API routing
- **Flask-CORS**: Enables cross-origin requests from Flutter web/mobile
- **Firebase Admin SDK**: Server-side Firestore access with service account credentials
- **Google Generative AI**: Official SDK for Gemini 2.5 Flash model interactions
- **Requests**: HTTP client for calling OpenWeather API and Hugging Face model endpoint
- **python-dotenv**: Loads .env file for secure API key management

### Frontend
- **Flutter**: Google's cross-platform UI framework (Android, iOS, Web, Desktop)
- **Firebase Auth**: Managed authentication with email/password support
- **dash_chat_2**: Production-ready chat UI with message bubbles, input field, media support
- **http**: Dart HTTP client for REST API communication
- **image_picker**: Platform-agnostic camera/gallery image selection
- **geolocator**: GPS location services with permission handling
- **geocoding**: Reverse geocoding (lat/lon → place name) via platform APIs
- **connectivity_plus**: Real-time network status monitoring
- **shared_preferences**: Persistent key-value storage for caching
- **intl**: Date formatting with locale support

---

## Business Logic Summary

### Core Entities
1. **Farmers (Users)**: Firebase Auth users with profiles (name, location, phone, language)
2. **Crops**: Farmer-owned crop records with name, area, sowing date, lifecycle tracking
3. **Chats**: AI conversation threads with message history and timestamps
4. **Suggestions**: AI-generated, weather-aware farming advice tied to real crop data

### Relationships
- User **has many** Crops (1:N via subcollection)
- User **has many** Chats (1:N via subcollection)
- User **has one** Profile (1:1 via subcollection/document)
- Crop data **influences** Suggestions (crop names + days_old used in Gemini prompts)
- Weather data **influences** Suggestions (temperature, humidity, forecast used in Gemini prompts)
- Chat **contains many** Messages (embedded array)

### Business Rules
1. Every API interaction requires a valid user_id (Firebase Auth UID)
2. Crops belong exclusively to the user who created them
3. Disease detection requires a valid crop/plant image (Gemini validates)
4. Suggestions are personalized per user's actual crops and local weather
5. Chat context is limited to last 5 messages (for cost efficiency)
6. Profile auto-creates on first update (upsert pattern)
7. Cache invalidation is time-based + location-based (for weather)

---

## API Response Formats

### Success Response
```json
{
  "success": true,
  "message": "Operation successful",
  "data": { /* resource data */ }
}
```

### Error Response
```json
{
  "error": "User-friendly error description"
}
```

### Suggestions Response Example
```json
{
  "success": true,
  "suggestions": {
    "first": {
      "text": "Water your wheat early morning - temperature reaching 35°C",
      "category": "irrigation",
      "crop": "Wheat",
      "priority": "high"
    },
    "second": { "text": "...", "category": "protection", "crop": "Rice", "priority": "medium" },
    "third": { "text": "...", "category": "care", "crop": "Tomato", "priority": "high" },
    "fourth": { "text": "...", "category": "pest_control", "crop": "Cotton", "priority": "low" }
  }
}
```

### Disease Detection Response Example
```json
{
  "success": true,
  "predicted_label": "Tomato Late Blight",
  "gemini_explanation": "Late blight is caused by Phytophthora infestans...",
  "chat_id": "uuid-string",
  "user_id": "firebase-auth-uid",
  "is_new_chat": true
}
```

### Crop List Response Example
```json
{
  "crops": [
    {
      "id": "uuid-crop-id",
      "name": "Tomato",
      "type": "Vegetable",
      "plantedDate": "2024-01-15",
      "area": "2"
    }
  ],
  "userId": "firebase-auth-uid"
}
```

---

## Context for LLM Understanding

### What Makes This App Unique
1. **Custom ML Model**: Self-trained 13-class Keras CNN for plant disease detection (not third-party API)
2. **Two-Stage Image Pipeline**: Gemini validates crop image BEFORE running disease model
3. **Multi-AI Orchestration**: Gemini (NLP) + Custom Keras (Vision) + OpenWeather (Data) in single workflow
4. **Triple Fallback Strategy**: AI suggestions gracefully degrade from Gemini JSON → Gemini text → rule-based
5. **4-Tier Caching**: Memory → SharedPreferences → API → Dummy data for all data types
6. **Farmer-Centric Design**: Designed for Indian farmers with regional defaults (Agra fallback), multi-language preference, agricultural domain knowledge

### Technical Highlights
- Full-stack: Flutter 3.7 + Flask 3.1 + Firebase + Gemini 2.5 Flash
- Glassmorphic UI with custom Lufga font and staggered animations
- Robust offline handling with cached data display and network monitoring
- Production-deployed on Render with Gunicorn WSGI server
- 88 MB custom ML model hosted on Hugging Face

### Potential Code Analysis Points
- **Disease Detection Pipeline**: Two-stage validation in `analyze_image()` endpoint
- **Fallback Chain**: `generate_farming_suggestions_with_gemini()` → `parse_text_suggestions()` → `generate_fallback_suggestions()`
- **CropCache**: Static 2-tier cache with full CRUD + persistent storage synchronization
- **WeatherService**: Haversine formula for location-based cache validation
- **AuthWrapper**: StreamBuilder-based reactive auth state management
- **Animation Guards**: Static `_hasAnimatedOnce` flags for one-time entrance animations

### Common User Flows
1. **New Farmer Journey**: Signup → Complete Profile → Add Crops → View Weather → Get AI Suggestions
2. **Disease Detection Flow**: Open Chat → Upload Plant Image → See Disease Prediction → Read Treatment Advice
3. **Daily Farming Flow**: Open Home → See Weather → Read 4 Personalized Suggestions → Go to Plantation → See Daily Tip
4. **Crop Management Flow**: Open Manage → View Crops → Add New Crop → Long-press Crop → Update/Delete

---

## Additional Resources

### Documentation
- [Flutter Documentation](https://docs.flutter.dev/)
- [Flask Documentation](https://flask.palletsprojects.com/)
- [Firebase Documentation](https://firebase.google.com/docs)
- [Gemini AI](https://ai.google.dev/docs)
- [OpenWeatherMap API](https://openweathermap.org/api)
- [Hugging Face Inference API](https://huggingface.co/docs/api-inference)

### NPM/Pub Packages
- [dash_chat_2](https://pub.dev/packages/dash_chat_2)
- [geolocator](https://pub.dev/packages/geolocator)
- [geocoding](https://pub.dev/packages/geocoding)
- [connectivity_plus](https://pub.dev/packages/connectivity_plus)

---

**Last Updated**: January 04, 2026  
**Version**: 2.1.0  
**Developer**: Yogita Kumari (yk30072004@gmail.com)
