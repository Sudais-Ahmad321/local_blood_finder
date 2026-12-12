# Local Blood Donor Finder App

A Flutter mobile application that helps patients quickly find nearby blood donors during emergencies. Built as a BS Computer Science Final Year Project.

---

## Features

| Category | Feature |
|---|---|
| Auth | Firebase Phone OTP — no passwords stored |
| Search | GPS-based radius search (1–50 km) with blood group filter |
| Geo queries | geoflutterfire_plus — no full collection download |
| Privacy | Donor locations fuzzed on map (~300 m offset) |
| Contact | One-tap call & pre-filled WhatsApp message |
| Emergency | Post urgent blood requests; donors respond in-app |
| Eligibility | 56-day configurable cooldown tracker with local notifications |
| Donation log | Donors record their donation history |
| Moderation | Report system + admin verification & disable panel |
| Roles | Donor / Patient / Both / Admin |

---

## Tech Stack

- **Flutter** 3.x (Dart 3, null-safe)  
- **Firebase** — Auth (Phone OTP), Cloud Firestore  
- **geoflutterfire_plus** — server-side geospatial queries  
- **google_maps_flutter** — interactive map with fuzzy donor markers  
- **flutter_riverpod** — state management  
- **flutter_local_notifications** — eligibility reminders  
- **url_launcher** — phone dialer & WhatsApp  
- **geolocator** — GPS  
- **permission_handler** — runtime permissions  

---

## Prerequisites

| Tool | Version |
|---|---|
| Flutter SDK | ≥ 3.0.0 |
| Dart SDK | ≥ 3.0.0 |
| Android Studio / VS Code | Latest |
| Firebase account | Free Spark plan sufficient for development |
| Google Cloud account | For Maps & Places APIs |

---

## Setup Instructions

### 1. Clone and install dependencies

```bash
git clone <your-repo-url>
cd local_blood_donor_finder
flutter pub get
```

### 2. Firebase Setup

#### 2a. Create a Firebase project

1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. Click **Add project** → give it a name → Continue
3. Disable Google Analytics (optional) → **Create project**

#### 2b. Enable Phone Authentication

1. In the Firebase Console → **Authentication** → **Sign-in method**
2. Enable **Phone**
3. Save

#### 2c. Create Firestore Database

1. Firebase Console → **Firestore Database** → **Create database**
2. Start in **production mode** (security rules will be deployed separately)
3. Choose the closest region (e.g. `asia-south1` for Pakistan)

#### 2d. Deploy Firestore Security Rules

```bash
# Install Firebase CLI if not already installed
npm install -g firebase-tools

firebase login
firebase init firestore      # select your project
# It will ask for rules file → enter: firestore.rules
# It will ask for indexes file → enter: firestore.indexes.json

firebase deploy --only firestore:rules,firestore:indexes
```

#### 2e. Generate `firebase_options.dart`

```bash
# Install FlutterFire CLI
dart pub global activate flutterfire_cli

# Configure (run from project root)
flutterfire configure
```

Select your Firebase project and platforms (Android, iOS).  
This replaces `lib/firebase_options.dart` automatically.

> ⚠️ **Never commit the real `firebase_options.dart` to source control.**

#### 2f. Add `google-services.json`

Download from Firebase Console → Project Settings → Your apps → Android  
Place at: `android/app/google-services.json`

---

### 3. Google Maps Setup

#### 3a. Enable APIs in Google Cloud Console

1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Select the same project linked to Firebase
3. Enable these APIs:
   - **Maps SDK for Android**
   - **Maps SDK for iOS** (if targeting iOS)
   - **Geocoding API** (optional)

#### 3b. Create a restricted API key

1. APIs & Services → **Credentials** → **Create Credentials** → API Key
2. Restrict to:
   - **Application restrictions**: Android apps
   - Add your package name: `com.example.local_blood_donor_finder`
   - Add the SHA-1 fingerprint of your debug keystore
3. **API restrictions**: restrict to Maps SDK for Android only

#### 3c. Add the key to AndroidManifest.xml

In `android/app/src/main/AndroidManifest.xml`, replace:
```xml
android:value="YOUR_GOOGLE_MAPS_API_KEY"
```
with your actual key.

> ⚠️ **Do not commit real API keys to source control.**  
> Use environment variables or a secrets manager in production.

---

### 4. Android Configuration

Minimum SDK is already set to **21** (Android 5.0+) in `android/app/build.gradle`.

Run on a real device or emulator:
```bash
flutter run
```

For a release build:
```bash
flutter build apk --release
```

---

## Firestore Database Structure

```
users/
  {userId}/
    name            : String
    phoneNumber     : String
    bloodGroup      : String     (e.g. "O+")
    role            : String     ("donor" | "patient" | "both" | "admin")
    latitude        : Number
    longitude       : Number
    geo/            : Map        {geohash, geopoint}  ← geoflutterfire_plus
    location        : String     (human-readable label)
    lastDonationDate: Timestamp  (nullable)
    isAvailable     : Boolean
    isVerified      : Boolean
    isDisabled      : Boolean    (default false)
    createdAt       : Timestamp
    updatedAt       : Timestamp

emergencyRequests/
  {requestId}/
    patientId       : String
    patientName     : String
    patientPhone    : String
    bloodGroup      : String
    unitsRequired   : Number
    hospitalName    : String
    latitude        : Number
    longitude       : Number
    emergencyLevel  : String     ("Critical" | "Urgent" | "Normal")
    message         : String
    status          : String     ("open" | "partially_fulfilled" | "fulfilled" | "cancelled" | "expired")
    responsesCount  : Number
    createdAt       : Timestamp
    expiresAt       : Timestamp

emergencyResponses/
  {responseId}/
    requestId       : String
    donorId         : String
    donorName       : String
    donorPhone      : String
    donorBloodGroup : String
    status          : String     ("accepted" | "declined")
    createdAt       : Timestamp

reports/
  {reportId}/
    reporterId      : String
    reportedUserId  : String
    reportedUserName: String
    reason          : String
    description     : String
    status          : String     ("pending" | "reviewed" | "dismissed" | "action_taken")
    createdAt       : Timestamp

donations/
  {donationId}/
    donorId         : String
    donationDate    : Timestamp
    donationType    : String
    hospitalName    : String     (nullable)
    createdAt       : Timestamp
```

---

## Project Architecture

```
lib/
├── main.dart
├── firebase_options.dart       ← auto-generated, never commit
│
├── core/
│   ├── constants/
│   │   ├── app_constants.dart  ← DONATION_COOLDOWN_DAYS = 56
│   │   └── blood_groups.dart
│   ├── theme/
│   │   └── app_theme.dart      ← Material 3 emergency red theme
│   └── utils/
│       ├── app_date_utils.dart ← eligibility calculation
│       ├── location_utils.dart ← distance, fuzz, format
│       └── validators.dart
│
├── models/                     ← Pure Dart data classes (fromFirestore / toFirestore)
│
├── services/                   ← External integrations
│   ├── auth_service.dart       ← Firebase Phone Auth
│   ├── firestore_service.dart  ← All Firestore + geo queries
│   ├── location_service.dart   ← Geolocator
│   ├── notification_service.dart
│   └── communication_service.dart ← url_launcher (call / WhatsApp)
│
├── providers/
│   └── providers.dart          ← Riverpod providers & state notifiers
│
├── widgets/                    ← Reusable UI components
│
└── screens/
    ├── auth/                   ← Splash, Login, OTP, ProfileSetup
    ├── home/                   ← Main dashboard with bottom nav
    ├── donor/                  ← Donor dashboard, registration, history, eligibility
    ├── patient/                ← Blood search, results, donor details
    ├── map/                    ← Google Maps with fuzzy donor pins
    ├── emergency/              ← Create request, details, my requests
    ├── profile/                ← User profile, settings, report user
    └── admin/                  ← Dashboard, user mgmt, reports, verification
```

---

## Configurable Constants

Edit `lib/core/constants/app_constants.dart`:

| Constant | Default | Description |
|---|---|---|
| `donationCooldownDays` | `56` | Minimum days between whole-blood donations |
| `searchRadii` | `[1,3,5,10,20,50]` | Available km options in search |
| `locationFuzzKm` | `0.3` | Max privacy offset applied to donor map pins |

---

## Admin Setup

To promote a user to admin:

**Option A — Firestore Console (manual)**  
1. Open Firebase Console → Firestore  
2. Navigate to `users/{uid}`  
3. Change `role` to `"admin"`

**Option B — Firebase Custom Claims (recommended for production)**  
Deploy a Cloud Function:
```javascript
exports.setAdminClaim = functions.https.onCall(async (data, context) => {
  if (context.auth.token.admin !== true) throw new functions.https.HttpsError('permission-denied');
  await admin.auth().setCustomUserClaims(data.uid, { admin: true });
  return { success: true };
});
```

---

## Privacy & Security Notes

- **Exact donor GPS coordinates are never shown** to patients on the map. A random offset of up to 300 m is applied before rendering markers.  
- Firebase Phone Auth is used exclusively — no passwords are stored anywhere.  
- Firestore Security Rules enforce that users can only modify their own data; admin operations require the admin role.  
- API keys in `AndroidManifest.xml` and `firebase_options.dart` must be restricted in Google Cloud Console and must not be committed to source control.  
- This app is a **communication platform only**. It does not medically verify donors or guarantee blood compatibility.

---

## Medical Disclaimer

> This application helps users locate and contact potential blood donors. Blood donation eligibility, compatibility, and medical suitability must be confirmed by qualified healthcare professionals or the relevant blood bank/hospital.

---

## Known Limitations

1. **Geo query composite indexes** — Firestore requires composite indexes for `(isAvailable + bloodGroup + geo.geohash)`. These are defined in `firestore.indexes.json` and deployed via Firebase CLI. If queries fail, deploy the indexes.  
2. **OTP on emulator** — Firebase Phone Auth does not work reliably on Android emulators. Test on a real device or use the Firebase test phone numbers feature.  
3. **Maps on emulator** — Google Maps requires Google Play Services. Use a physical device or a Play-enabled emulator.  
4. **Push notifications for emergency requests** — The current implementation uses in-app streams. FCM-based push notifications can be added as a future enhancement.  
5. **iOS not fully configured** — iOS-specific configuration (GoogleService-Info.plist, Info.plist permission strings) is required for iOS builds.

---

## Testing Checklist

- [ ] Phone OTP login (valid number)  
- [ ] Invalid phone number error  
- [ ] Wrong OTP error  
- [ ] OTP timeout / resend  
- [ ] Profile creation (all roles)  
- [ ] Donor profile update with GPS  
- [ ] Location permission denied  
- [ ] Blood group search  
- [ ] Radius selection + search  
- [ ] Empty results state  
- [ ] Map view with donor markers  
- [ ] Call button opens dialer  
- [ ] WhatsApp button (installed)  
- [ ] WhatsApp not installed error  
- [ ] Availability toggle  
- [ ] Eligibility calculation (eligible / not eligible / never donated)  
- [ ] Donation record addition  
- [ ] Emergency request creation  
- [ ] Donor response to request  
- [ ] Patient cancels request  
- [ ] Report donor  
- [ ] Admin: view users  
- [ ] Admin: disable user  
- [ ] Admin: verify donor  
- [ ] Admin: review report  
- [ ] Security: user cannot edit another user's profile  

---

## License

For academic/educational use. See your institution's academic integrity policy before redistribution.
