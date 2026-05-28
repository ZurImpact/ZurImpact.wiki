## Firebase Authentication
**Purpose:** User registration, login, token issuance
- Frontend uses the Firebase SDK directly for sign-in
- Backend uses the Firebase Admin SDK for token validation
- Configuration: Firebase Console → Project settings → Service account
---
## Google Maps API
**Purpose:** Map with GPS points on the action detail page
- Embedded directly in the **frontend**
- API key is restricted to specific domains (no unrestricted key!)
---
## SendGrid
**Purpose:** Transactional emails (e.g. welcome email, credit confirmation)
- Used in the **backend** via the SendGrid Java SDK
---
> ⚠️ **Important:** All API keys and secrets do **not** belong in the repository. They are managed as Kubernetes Secrets or GitHub Actions Secrets.
